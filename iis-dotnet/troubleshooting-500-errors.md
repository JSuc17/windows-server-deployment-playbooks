# Troubleshooting IIS and ASP.NET Core 500 Errors

This guide documents common checks for HTTP 500 errors when hosting ASP.NET Core applications behind IIS.

## Common Error Types

### HTTP Error 500.30

Usually means the ASP.NET Core application failed to start.

Possible causes:

* Missing .NET runtime
* Incorrect connection string
* Missing environment variables
* Application crash during startup
* Invalid permissions
* Database connection failure

### HTTP Error 500.31

Usually means the required ASP.NET Core runtime is missing.

Check installed runtimes:

```powershell
dotnet --list-runtimes
```

### HTTP Error 502.5

Usually means IIS cannot reach the backend process.

Possible causes:

* Application is not running
* Wrong local port
* Kestrel crashed
* Reverse proxy rule is incorrect
* Firewall is blocking traffic

## Basic Checks

### Check if the application is running

```powershell
netstat -ano | findstr ":5000"
```

### Test the backend locally

```powershell
curl http://localhost:5000
```

### Check installed .NET runtimes

```powershell
dotnet --info
dotnet --list-runtimes
```

### Check Windows Event Viewer

Open:

```text
Event Viewer > Windows Logs > Application
```

Look for application startup errors, .NET runtime errors, or IIS-related messages.

## IIS Checks

Review:

* Site bindings
* Application pool identity
* Physical path
* Folder permissions
* SSL certificate
* Reverse proxy rules
* URL Rewrite rules
* ARR proxy settings

## Application Pool Recommended Settings

```text
.NET CLR Version: No Managed Code
Managed Pipeline Mode: Integrated
Start Mode: AlwaysRunning
```

## Logs

Useful places to check:

```text
C:\inetpub\logs\LogFiles
Event Viewer
Application-specific logs folder
stdout logs if enabled
```

## Security Notes

Avoid enabling detailed errors permanently in production.

Use detailed logs only for troubleshooting and disable them once the issue is resolved.
