## Installation Script

Forwarding Data Via Agent
```
powershell -ExecutionPolicy Bypass -Command "Invoke-WebRequest -Uri 'https://install.middleware.io/apm/dotnet/iis-instrumentation.ps1' -OutFile 'iis-instrumentation.ps1'; .\\iis-instrumentation.ps1 -OtlpEndpoint 'https://localhost:9320/' -ApiKey '5xrocjh0p5ir233mvi34dvl5bepnyqri3rqb'"
```

Sending data directly to Middleware Platform
```
powershell -ExecutionPolicy Bypass -Command "Invoke-WebRequest -Uri 'https://install.middleware.io/apm/dotnet/iis-instrumentation.ps1' -OutFile 'iis-instrumentation.ps1'; .\\iis-instrumentation.ps1 -OtlpEndpoint '<MW_TARGET>' -ApiKey '<MW_API_KEY>'"
```


## Testing for a particular AppPool (Command Prompt)
```
%SystemRoot%\System32\inetsrv\appcmd.exe list apppool "DefaultAppPool" /config
```

