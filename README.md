# Windows Server Deployment Playbooks

Deployment guides and troubleshooting playbooks for Windows Server, IIS, .NET, Next.js, SQL Server, and Nginx reverse proxy scenarios.

This repository documents practical deployment patterns used in real infrastructure environments, focused on web applications, backend services, reverse proxies, and common production troubleshooting cases.

## Purpose

The goal of this repository is to provide clear and reusable deployment notes for IT infrastructure, support, and junior DevOps scenarios.

These playbooks are focused on:

* Windows Server application hosting
* IIS reverse proxy configurations
* ASP.NET Core / Kestrel deployments
* Next.js deployments on Windows Server
* SQL Server application environments
* Nginx reverse proxy scenarios
* Common troubleshooting steps for production issues

## Repository Structure

```text
windows-server-deployment-playbooks/
├── iis-dotnet/
│   ├── kestrel-reverse-proxy.md
│   ├── web-config-example.md
│   └── troubleshooting-500-errors.md
├── nextjs-windows/
│   └── nextjs-iis-reverse-proxy.md
└── nginx/
    └── reverse-proxy-example.md
```

## Technologies

* Windows Server
* IIS
* ASP.NET Core
* Kestrel
* Next.js
* Node.js
* SQL Server
* Nginx
* Reverse Proxy
* Web.config
* Application Request Routing
* URL Rewrite

## Use Cases

This repository is useful for:

* Deploying .NET backend services on Windows Server
* Hosting frontend applications behind IIS
* Configuring IIS as a reverse proxy
* Connecting frontend and backend services
* Troubleshooting HTTP 500 errors
* Preparing applications for internal or external access
* Documenting infrastructure deployment processes

## Security Notice

No real credentials, private IPs, internal domains, customer information, or company data are included.

All examples use generic domains, local addresses, and placeholder values.
