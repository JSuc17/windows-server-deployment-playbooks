# Next.js on Windows Server behind IIS Reverse Proxy

This guide explains how to host a Next.js application on Windows Server using Node.js and IIS as a reverse proxy.

## Scenario

The Next.js application runs locally using Node.js:

```text
http://localhost:3000
```

IIS receives external requests and forwards them to the local Next.js process.

## Basic Flow

```text
Client Browser
      ↓
IIS Website
      ↓
Reverse Proxy
      ↓
Next.js running on localhost:3000
```

## Requirements

* Windows Server
* Node.js installed
* IIS installed
* URL Rewrite module
* Application Request Routing module
* Next.js application built successfully

## Build Application

```powershell
npm install
npm run build
```

## Start Application

```powershell
npm run start
```

Or:

```powershell
npx next start -p 3000
```

## Verify Local Port

```powershell
netstat -ano | findstr ":3000"
```

Test locally:

```powershell
curl http://localhost:3000
```

## IIS web.config Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="ReverseProxyToNextJS" stopProcessing="true">
          <match url="(.*)" />
          <action type="Rewrite" url="http://localhost:3000/{R:1}" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

## Important Notes

Do not publish a Next.js application as a static IIS website unless the project was specifically exported as static.

For most Next.js applications, IIS should work as a reverse proxy to the Node.js process.

## Common Issues

### Connection Refused

Check if the Next.js process is running:

```powershell
netstat -ano | findstr ":3000"
```

If there is no process listening on port 3000, start the application again.

### Build Failed

Common causes:

* Missing dependencies
* Node.js version mismatch
* Environment variables missing
* Permission issues in the project folder
* Corrupted `node_modules` folder

Possible fix:

```powershell
Remove-Item -Recurse -Force node_modules
Remove-Item package-lock.json
npm install
npm run build
```

### Blank Page

Check:

* Browser console
* Application logs
* Incorrect base URL
* Missing environment variables
* Reverse proxy path issues
* API URL pointing to the wrong backend

### 502 Bad Gateway

This usually means IIS cannot reach the Next.js process.

Check:

* The Next.js app is running
* The port is correct
* ARR proxy is enabled
* The firewall is not blocking the connection
* The reverse proxy rule points to the correct local URL

## Security Notes

* Do not expose `.env` files.
* Use `.env.example` for documentation.
* Avoid publishing internal URLs or private IPs.
* Use HTTPS in production environments.
* Keep production secrets outside the repository.

## Example Use Case

This deployment pattern is useful when a frontend application needs to run as a Node.js process but must be exposed through IIS using a domain, SSL certificate, and standard Windows Server hosting configuration.
