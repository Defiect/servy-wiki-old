Servy includes a command-line interface (CLI) designed for full scripting, automated deployments, and seamless integration into CI/CD pipelines.

The CLI offers a lightweight, script-friendly alternative to the GUI, focusing on automation and headless use cases while leveraging the same core service management logic as the desktop application.

You can either download the standalone portable CLI executable or install the full Servy application.

If you choose to install Servy, the CLI executable will be available at:
```
C:\Program Files\Servy\cli\servy-cli.exe 
```

## Basic Usage
To get started, open a command prompt or PowerShell window, navigate to the CLI folder, and run:
```
PS C:\Program Files\Servy\cli> .\servy-cli help
Servy.CLI 1.0.0+98dbe218852cc1ca08a0734aee4003a039dae976
Copyright © 2025 Akram El Assas. All rights reserved.

  install      Install a new service.

  uninstall    Uninstall a service.

  start        Start a Windows service.

  stop         Stop a Windows service.

  restart      Restart a Windows service.

  help         Display more information on a specific command.

  version      Display version information.
```

## Command Help
For detailed help on any command, append the command name after `--help`. For example, to get help for the `start` command:
```
PS C:\Program Files\Servy\cli> .\servy-cli help start
Servy.CLI 1.0.0+98dbe218852cc1ca08a0734aee4003a039dae976
Copyright © 2025 Akram El Assas. All rights reserved.

  -n, --name    Required. Name of the service to start.

  --help        Display this help screen.

  --version     Display version information.
```

## Install Command
The main command for installing a Windows service is `install`. Here is its detailed usage:

```
PS C:\Program Files\Servy\cli> .\servy-cli help install
Servy.CLI 1.0.0+f378d8ba516abe3387f3c4975691ef97a133d555
Copyright © 2025 Akram El Assas. All rights reserved.

  -n, --name              Required. Unique service name to install.

  -d, --description       Description of the service.

  -p, --path              Required. Path to the executable process.

  --startupDir            Startup directory for the process.

  --params                Additional parameters for the process.

  --startupType           Service startup type. Options: Automatic, Manual, Disabled.

  --priority              Process priority level. Options: Idle, BelowNormal, Normal, AboveNormal, High, RealTime.

  --stdout                Path to stdout log file.

  --stderr                Path to stderr log file.

  --enableRotation        Enable log rotation.

  --rotationSize          Log rotation size in bytes.

  --enableHealth          Enable health monitoring.

  --heartbeatInterval     Heartbeat interval in seconds.

  --maxFailedChecks       Maximum allowed failed health checks.

  --recoveryAction        Recovery action on failure. Options: None, RestartService, RestartProcess, RestartComputer.

  --maxRestartAttempts    Maximum restart attempts on failure.

  --env                   Environment variables for the process. Enter variables in the format varName=varValue,
                          separated by semicolons (;). Use \= to escape '=' and \; to escape ';'. To include a 
                          literal backslash before '=' or ';', use double backslashes (\\).

  --deps                  Specify one or more Windows service names (not display names) that this service depends 
                          on separated with semicolons (;). Use service key names without spaces or special 
                          characters. Each dependency service must be installed and running before this service 
                          can start. If a dependency's start type is Automatic, Windows will try to start it 
                          automatically before this service. If a dependency fails to start or is disabled, 
                          this service will not start.

  --user                  The service account username (e.g., .\username, DOMAIN\username).

  --password              The service account password.

  --help                  Display this help screen.

  --version               Display version information.
```

Below is an example usage of the `install` command:
````
.\servy-cli install `
  --name "MyService" `
  --description "My custom service" `
  --path "C:\Apps\MyService.exe" `
  --startupDir "C:\Apps" `
  --params "--mode production" `
  --startupType Automatic `
  --priority Normal `
  --stdout "C:\Logs\myservice_stdout.log" `
  --stderr "C:\Logs\myservice_stderr.log" `
  --enableRotation true `
  --rotationSize 10485760 `
  --enableHealth true `
  --heartbeatInterval 10 `
  --maxFailedChecks 3 `
  --recoveryAction RestartService `
  --maxRestartAttempts 5 `
  --env "ENV_VAR1=VAL1; ENV_VAR2=VAL2;" `
  --deps "MongoDB; MySQL80" `
  --user ".\username" `
  --password "secret"
````

## Additional Commands
* `uninstall` — Uninstall an existing service by name.
* `start` — Start a Windows service by name.
* `stop` — Stop a Windows service by name.
* `restart` — Restart a Windows service by name.
* `version` — Show CLI version.

## Tips
* Always run the CLI with Administrator privileges when executing commands that modify Windows services.
* Use the `--help` flag with any command to display detailed usage information and available options.
* When automating with scripts or CI/CD pipelines, rely on the CLI's exit codes: `0` indicates success, any other value indicates failure.
* Ensure that log file paths are writable by the user account under which the service runs to avoid permission issues.

