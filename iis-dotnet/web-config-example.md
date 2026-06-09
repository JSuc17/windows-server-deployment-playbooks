# IIS web.config Reverse Proxy Examples

This document contains generic `web.config` examples for IIS reverse proxy scenarios.

## Reverse Proxy to ASP.NET Core / Kestrel

Use this when the backend application runs locally on Kestrel.

Example backend URL:

```text
http://localhost:5000
```

Example `web.config`:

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

## Reverse Proxy to Next.js

Use this when the frontend application runs as a Node.js process.

Example frontend URL:

```text
http://localhost:3000
```

Example `web.config`:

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

## Requirements

Before using these examples, make sure these IIS components are installed:

* IIS
* URL Rewrite
* Application Request Routing
* ARR proxy enabled

## Common Notes

* Use `localhost` when the application runs on the same server.
* Use a private IP only when the application runs on another internal server.
* Do not expose backend ports directly unless required.
* Use HTTPS at the IIS or reverse proxy layer in production.
