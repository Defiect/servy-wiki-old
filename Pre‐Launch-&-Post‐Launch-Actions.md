# Pre-Launch & Post-Launch Actions

Servy supports running an **optional script or executable before the main service starts**. This can be used for tasks like:

- Preparing or generating configuration files  
- Fetching secrets or credentials dynamically  
- Running any setup or initialization required before the main process  

## Pre-Launch Settings

- **Pre-Launch Executable Path** – full path to the pre-launch script or executable  
- **Pre-Launch Startup Directory** – working directory for the pre-launch process (optional; defaults to main service working directory)  
- **Pre-Launch Parameters** – command-line arguments for the pre-launch executable  
- **Pre-Launch Environment Variables** – optional environment variables for the pre-launch process (same format as main process)  
- **Pre-Launch Stdout/Stderr File Paths** – log files for capturing output and errors  
- **Pre-Launch Timeout (seconds)** – maximum allowed time per attempt (default: 30 seconds)  
- **Pre-Launch Retry Attempts** – number of retries on failure (default: 0)  
- **Ignore Failure** – if enabled, service startup proceeds even if pre-launch script fails  

The pre-launch script is executed **synchronously**. If it fails or times out (and **Ignore Failure** is disabled), the main service will not start.

## CLI Example

```powershell
.\servy-cli install `
  -n MyService `
  -d "Runs app with dynamic config" `
  -p "C:\Apps\App\App.exe" `
  --startupDir "C:\Apps\App" `
  --params "--mode=production" `
  --preLaunchPath "C:\Scripts\GenerateConfig.ps1" `
  --preLaunchStartupDir "C:\Scripts" `
  --preLaunchParams "-VaultUrl https://vault.example.com -SecretName AppSecrets" `
  --preLaunchEnv "ENV=production;API_KEY=abcdef123" `
  --preLaunchStdout "C:\Logs\prelaunch_stdout.log" `
  --preLaunchStderr "C:\Logs\prelaunch_stderr.log" `
  --preLaunchTimeout "60" `
  --preLaunchRetryAttempts "2" `
  --preLaunchIgnoreFailure `
  --user ".\serviceuser" `
  --password "P@ssw0rd!" `
  --enableHealth `
  --heartbeatInterval "30" `
  --maxFailedChecks "3" `
  --recoveryAction "RestartService" `
  --maxRestartAttempts "5" `
  --stdout "C:\Logs\service_stdout.log" `
  --stderr "C:\Logs\service_stderr.log" `
  --enableRotation `
  --rotationSize "10485760"
```