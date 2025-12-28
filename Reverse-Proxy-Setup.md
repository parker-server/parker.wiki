Running Parker behind a reverse proxy (like Nginx, Caddy, or Traefik) allows you to use HTTPS, custom domains, and subpaths (e.g., yourdomain.com/comics).

1. Required Environment Variables
To correctly handle redirects and protocol detection, you must update these variables in your .env:

BASE_URL: Set this to your subpath (e.g., /comics) or / for root.

TRUSTED_PROXIES: Add the internal IP of your proxy container (usually 127.0.0.1 or the Docker gateway IP like 172.18.0.1).

ALLOWED_ORIGINS: Add your public domain (e.g., https://comics.example.com).

2. Nginx Configuration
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

3. Caddy Configuration
Caddy handles most headers automatically, but you must ensure the subpath is handled correctly:

```
comics.example.com {
    handle_path /comics/* {
        reverse_proxy parker:8000
    }
}
```

4. Troubleshooting
Mixed Content Errors: If your browser blocks images, ensure TRUSTED_PROXIES is set correctly so Parker knows the connection is https.

Broken Links: Verify that BASE_URL in Parker matches the subpath defined in your proxy.

Share Button Failure: Sharing and Clipboard features require an HTTPS connection; they will be disabled on standard http.




