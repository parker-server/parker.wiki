Running Parker behind a reverse proxy (like Nginx, Caddy, or Traefik) allows you to use HTTPS, custom domains, and subpaths (e.g., yourdomain.com/comics).

### Docker Run Configuration

If you are deploying Parker behind a proxy using a standard docker run command, you must pass the following environment variables to ensure the backend correctly recognizes your subpath and secure protocol (HTTPS):

- BASE_URL: The subpath your proxy is listening on (e.g., -e BASE_URL=/comics).
- TRUSTED_PROXIES: The internal IP address of your Nginx, Caddy, or Traefik container (e.g., -e TRUSTED_PROXIES="172.18.0.1").
- ALLOWED_ORIGINS: The full public URL of your Parker instance to allow browser-side requests (e.g., -e ALLOWED_ORIGINS="https://parker.example.com").

Why these flags are mandatory
Protocol Detection: Without TRUSTED_PROXIES, Parker may attempt to serve content over http instead of https, leading to "Mixed Content" warnings in your browser.

Correct Redirects: Setting the BASE_URL ensures that when you log in or out, Parker sends you to the correct subfolder (e.g., /comics/login) instead of the root of your domain.

Asset Loading: These flags inform the url_builder and get_route helpers to prepend the correct prefix to all your CSS, JS, and API calls.

### Docker Run with env file or Docker compose file

Required Environment Variables

To correctly handle redirects and protocol detection, you must update these variables in your .env:

- BASE_URL: Set this to your subpath (e.g., /comics) or / for root.
- TRUSTED_PROXIES: Add the internal IP of your proxy container (usually 127.0.0.1 or the Docker gateway IP like 172.18.0.1).
- ALLOWED_ORIGINS: Add your public domain (e.g., https://comics.example.com).

### Nginx Configuration
If using Nginx, ensure you pass the following headers so Parker’s ProxyHeadersMiddleware can identify secure connections:

```
location /comics/ {
    proxy_pass http://127.0.0.1:8000/; # Note the trailing slash
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
}
```

### Caddy Configuration
Caddy handles most headers automatically, but you must ensure the subpath is handled correctly:

```
comics.example.com {
    handle_path /comics/* {
        reverse_proxy parker:8000
    }
}
```

### Troubleshooting
Mixed Content Errors: If your browser blocks images, ensure TRUSTED_PROXIES is set correctly so Parker knows the connection is https.

Broken Links: Verify that BASE_URL in Parker matches the subpath defined in your proxy.

Share Button Failure: Sharing and Clipboard features require an HTTPS connection; they will be disabled on standard http.




