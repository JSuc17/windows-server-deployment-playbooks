# Nginx Reverse Proxy Example

This guide shows a generic Nginx reverse proxy configuration for exposing an internal application through a public domain.

## Scenario

An internal application is running on a private server:

```text
http://192.168.0.10:3000
```

Nginx receives external traffic for:

```text
https://app.example.com
```

And forwards it to the internal application.

## Basic Flow

```text
Client Browser
      ↓
Public Domain
      ↓
Nginx Reverse Proxy
      ↓
Internal Application Server
```

## Example Configuration

```nginx
server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://192.168.0.10:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

## Test Configuration

```bash
sudo nginx -t
```

## Reload Nginx

```bash
sudo systemctl reload nginx
```

## Common Checks

### Check if Nginx is running

```bash
sudo systemctl status nginx
```

### Test internal application from the Nginx server

```bash
curl http://192.168.0.10:3000
```

### Check listening ports

```bash
sudo ss -tulpn
```

### Check logs

```bash
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

## Common Issues

### 502 Bad Gateway

Possible causes:

* Internal application is down
* Wrong IP or port
* Firewall is blocking traffic
* Nginx cannot reach the upstream server

### 404 Not Found

Possible causes:

* Wrong location block
* Application route issue
* Incorrect base path

### WebSocket Issues

Make sure these headers are included:

```nginx
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

## Security Notes

* Use HTTPS in production.
* Do not expose private services directly.
* Keep internal IPs and real domains out of public repositories.
* Use placeholder values in documentation.
