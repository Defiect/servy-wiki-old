Servy includes **built-in health monitoring** to ensure that your services are running correctly and recover automatically from failures.  

### Health Monitoring Settings

- **Heartbeat Interval** – optional, default is 30 seconds. This is the frequency at which Servy checks if the service is responsive. Minimum is 5 seconds.  
- **Max Failed Checks** – optional, default is 3. The number of consecutive failed checks allowed before triggering a recovery action.  
- **Recovery Action** – optional. Defines what happens when health checks fail. Options:  
  - `RestartService` – restart the service  
  - `RestartProcess` – restart the process without full service restart  
  - `RestartComputer` – restart the host machine  
  - `None` – take no action  
- **Max Restart Attempts** – optional, default is 3. The maximum number of recovery attempts before giving up.

## CLI Options

- `--enableHealth` – Enable health monitoring.  
- `--heartbeatInterval` – Heartbeat interval in seconds.  
- `--maxFailedChecks` – Maximum allowed failed health checks.  
- `--recoveryAction` – Recovery action on failure. Options: `None`, `RestartService`, `RestartProcess`, `RestartComputer`.  
- `--maxRestartAttempts` – Maximum restart attempts on failure.  

## CLI Example
```powershell
.\servy-cli install `
  --name "My NodeJS Service" `
  --description "My NodeJS Server" `
  --path "C:\Program Files\nodejs\node.exe" `
  --startupDir "C:\Apps\App" `
  --params "C:\Apps\App\index.js" `
  --startupType Automatic `
  --priority Normal `
  --stdout "C:\Apps\App\stdout.log" `
  --stderr "C:\Apps\App\stderr.log" `
  --enableRotation `
  --rotationSize 10485760 `
  --enableHealth `
  --heartbeatInterval 10 `
  --maxFailedChecks 3 `
  --recoveryAction RestartService `
  --maxRestartAttempts 5 `
  --env "ENV_VAR1=VAL1; ENV_VAR2=VAL2;" `
  --deps "MongoDB; MySQL80" `
  --user ".\username" `
  --password "secret"
```

Tip: Combining **health monitoring** with **service dependencies** and **pre-launch scripts** ensures your services start reliably and automatically recover from failures.
