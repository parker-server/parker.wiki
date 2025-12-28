Running Parker behind a reverse proxy (like Nginx, Caddy, or Traefik) allows you to use HTTPS, custom domains, and subpaths (e.g., `yourdomain.com/comics`).

### Docker Run Configuration

If you are deploying Parker behind a proxy using a standard docker run command, you must pass the following environment variables to ensure the backend correctly recognizes your subpath and secure protocol (HTTPS):

- `BASE_URL`: The subpath your proxy is listening on (e.g., `-e BASE_URL=/comics`).
- `TRUSTED_PROXIES`: The internal IP address of your Nginx, Caddy, or Traefik container (e.g., `-e TRUSTED_PROXIES="172.18.0.1"`).
- `ALLOWED_ORIGINS`: The full public URL of your Parker instance to allow browser-side requests (e.g., `-e ALLOWED_ORIGINS="https://parker.example.com"`).

Why these flags are mandatory
Protocol Detection: Without TRUSTED_PROXIES, Parker may attempt to serve content over http instead of https, leading to "Mixed Content" warnings in your browser.

Correct Redirects: Setting the BASE_URL ensures that when you log in or out, Parker sends you to the correct subfolder (e.g., /comics/login) instead of the root of your domain.

Asset Loading: These flags inform the url_builder and get_route helpers to prepend the correct prefix to all your CSS, JS, and API calls.

### Docker Run with env file or Docker compose file

Required Environment Variables

To correctly handle redirects and protocol detection, you must update these variables in your .env:

- `BASE_URL`: Set this to your subpath (e.g., `/comics`) or `/` for root.
- `TRUSTED_PROXIES`: Add the internal IP of your proxy container (usually `127.0.0.1` or the Docker gateway IP like `172.18.0.1`).
- `ALLOWED_ORIGINS`: Add your public domain (e.g., `https://comics.example.com`).

### Nginx Configuration
If using Nginx, ensure you pass the following headers so Parker’s ProxyHeadersMiddleware can identify secure connections:

```nginx
location /parker/ {
    # Note the trailing slash
    proxy_pass http://127.0.0.1:8000/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # Tell FastAPI what the external prefix is
    proxy_set_header X-Forwarded-Prefix /parker;

    # Optional but recommended
    proxy_set_header X-Forwarded-Host $host;
}
```

### Caddy Configuration
Caddy handles most headers automatically, but you must ensure the subpath is handled correctly:

```caddy
parker.example.com {
    handle_path /parker/* {
        reverse_proxy parker:8000
    }
}
```

### Traefik Configuration
```yaml
version: "3.9"

services:
  traefik:
    image: traefik:v2.11
    command:
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
    ports:
      - "80:80"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro

  parker:
    image: ghcr.io/parker-server/parker:latest
    environment:
      BASE_URL: "parker"
    labels:
      - "traefik.enable=true"

      # Router: match /parker or anything under it
      - "traefik.http.routers.parker.rule=PathPrefix(`/parker`)"

      # EntryPoint
      - "traefik.http.routers.parker.entrypoints=web"

      # Middleware: strip the /parker prefix before forwarding
      - "traefik.http.middlewares.parker-strip.stripprefix.prefixes=/parker"

      # Attach middleware to router
      - "traefik.http.routers.parker.middlewares=parker-strip"

      # Service: forward to Parker’s internal port
      - "traefik.http.services.parker.loadbalancer.server.port=8000"

```

### Troubleshooting ⚠️

1. "Mixed Content" or Broken Share Button
   - **The Symptom**: Images don't load, or the "Share Stats" button in your Year in Review throws a security error.
   - **The Cause**: Parker thinks it is being accessed via `http` because the reverse proxy headers are being ignored.
   - **The Fix**: Ensure `TRUSTED_PROXIES` is set to the correct IP of your proxy. If you are on a private, isolated home network, you can use `TRUSTED_PROXIES="*"` to verify if this is the issue.

2. Redirects to `/login` instead of `/comics/login`
   - **The Symptom**: After logging out or an expired session, you are sent to a "404 Not Found" page at the root of your domain.
   - **The Cause**: The `BASE_URL` environment variable is missing or incorrect.
   - **The Fix**: Check your `docker run` flags or `.env` file to ensure `BASE_URL` matches the subpath configured in Nginx/Caddy.

3. 502 Bad Gateway
   - **The Symptom**: Nginx or Caddy shows a "502 Bad Gateway" error immediately.
   - **The Cause**: The proxy cannot reach the Parker container.
   - **The Fix**: 
      - Ensure both containers are on the same Docker network.
      - Verify Parker is listening on `HOST=0.0.0.0` (not `127.0.0.1`) inside the container.
      - Check that the proxy is pointing to the correct container name and port (e.g., `proxy_pass http://parker:8000;`).


