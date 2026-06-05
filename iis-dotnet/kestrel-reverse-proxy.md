# ASP.NET Core with Kestrel behind IIS Reverse Proxy

This guide explains a common deployment pattern where an ASP.NET Core backend runs with Kestrel on a local port and IIS acts as a reverse proxy.

## Scenario

The backend application runs locally using Kestrel:

```text
http://localhost:5000
```

IIS receives external requests and forwards them to the backend service.

Example:

```text
Client Browser
      ↓
IIS Website
      ↓
Reverse Proxy
      ↓
Kestrel Backend on localhost:5000
```

## Requirements

* Windows Server
* IIS installed
* ASP.NET Core Hosting Bundle
* URL Rewrite module
* Application Request Routing module
* Backend application published
* Application running on Kestrel

## Backend Example

The backend can be started with:

```powershell
dotnet MyApplication.dll
```

Or, if it is self-contained:

```powershell
.\MyApplication.exe
```

The application should listen on a local port, for example:

```text
http://localhost:5000
```

## IIS Reverse Proxy Concept

Instead of exposing Kestrel directly, IIS handles the external request and proxies it internally.

This allows IIS to manage:

* Bindings
* SSL certificates
* Hostnames
* Logging
* Reverse proxy rules
* Access control

## Example web.config

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="ReverseProxyToKestrel" stopProcessing="true">
          <match url="(.*)" />
          <action type="Rewrite" url="http://localhost:5000/{R:1}" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

## Common Checks

### Check if the backend is running

```powershell
netstat -ano | findstr ":5000"
```

### Test backend locally

```powershell
curl http://localhost:5000
```

### Check IIS bindings

Open IIS Manager and verify:

* Site name
* Hostname
* Port
* SSL certificate
* Physical path
* Application pool

### Check Application Pool

Recommended settings:

```text
.NET CLR Version: No Managed Code
Start Mode: AlwaysRunning
```

## Troubleshooting

### 500.30 Error

Usually related to the ASP.NET Core application failing to start.

Check:

* Application logs
* Event Viewer
* Missing runtime
* Incorrect connection string
* Wrong environment variables

### 502.5 Error

Usually related to IIS not being able to reach the backend process.

Check:

* Backend port
* Kestrel process
* Firewall rules
* Reverse proxy rule
* Application Request Routing proxy settings

## Security Notes

* Do not expose internal ports directly unless required.
* Use HTTPS at the IIS or reverse proxy layer.
* Keep secrets outside source code.
* Use environment variables or secure configuration providers.
