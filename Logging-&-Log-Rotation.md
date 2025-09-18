Servy provides flexible logging options for monitoring service output and errors, with optional log rotation to prevent logs from growing indefinitely.

### Logging Settings

- **Stdout/Stderr File Paths** – optional. Specify paths for standard output and error logs.  
- **Rotation Size** – optional. Maximum log file size in Megabytes (MB). Must be greater than 1 MB. When the limit is reached, logs are rotated automatically.

### Logs in Servy Manager

<img width="986" height="593" alt="servy-gui-logs" src="https://github.com/user-attachments/assets/53eba82a-a879-4aa6-8af8-68928fa5aa5a" />

- Important events are logged in **Windows Event Viewer** and can be browsed from **Servy Manager**.  
- **Logs Tab**: Quickly search logs by log level, date, and keyword for easy monitoring and troubleshooting.
- **Message Format**: Each log entry from a service starts with `[ServiceName]` followed by the actual message.  
  - Example: `[MyNodeJSService] Health monitoring started.`

## CLI Options

- `--stdout` – Path to stdout log file.  
- `--stderr` – Path to stderr log file.  
- `--enableRotation` – Enable log rotation.  
- `--rotationSize` – Log rotation size in Megabytes (MB).  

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
  --rotationSize 10485760
```

Tip: Combine log rotation with health monitoring and pre-launch scripts to maintain robust service management and avoid disk space issues.
