# Servy

Servy is a Windows application that lets you run any executable as a Windows service, with full control over configuration, monitoring, management and recovery, all via a clean graphical interface or CLI.

It supports Windows 7 SP1 through Windows 11 and Windows Server editions, and is designed for developers, sysadmins, and IT professionals who need reliable background execution for applications without rewriting them as services.

Use the sidebar to browse installation guides, configuration options, and more.

## Key Benefits

* Run any executable as a Windows service, whether it's Node.js, Python, .NET, Java, Go, Rust, PHP, Ruby, or any other app.
* Service management: Quickly monitor and manage all Servy services with Servy Manager.
* Custom working directory: Ensures apps behave correctly even if they rely on relative paths, config files, or local assets.
* Health checks and automatic recovery: Keeps services running reliably with configurable restart policies.
* Pre-launch scripts: Execute tasks like fetching secrets or preparing configs before starting the main service.
* Run post-launch script execution automatically after the application starts successfully.
* Modern, user-friendly UI: Real-time monitoring, logs, and status tracking for all services.
* Full CLI support: Automate service management in scripts, CI/CD pipelines, or batch deployments.
* Set service name, description, startup type, priority, environment variables, dependencies, and parameters.
* Run services as Local System, local user, domain account, or DOMAIN\gMSA$ for Group Managed Service Accounts.
* Redirect stdout and stderr to log files with automatic size-based rotation.
* Prevent orphaned and zombie processes with improved lifecycle management and resource cleanup.
* Monitor and manage services in real time.
* Compatible with Windows 7–11 x64 and Windows Server editions.

## Who is it for?

* Developers: Run development servers, scripts, or custom tools as services without extra setup.
* Sysadmins and IT professionals: Ensure critical background processes stay alive, monitored, and properly logged.
* Teams or organizations: Automate background services reliably across multiple machines.


<!--
## Documentation & Resources

* [Download](https://github.com/aelassas/servy/releases/latest)
* [Overview](./Overview)
* [Installation Guide](./Installation-Guide)
* [Usage](./Usage)
* [Servy Manager](./Servy-Manager)
* [Servy CLI](./Servy-CLI)
* [Servy PowerShell Module](./Servy-PowerShell-Module)
* [Servy Automation & CI/CD](Servy-Automation-&-CI-CD)
* [Integration with Monitoring Tools](./Integration-with-Monitoring-Tools)
* [Service Event Notifications](./Service-Event-Notifications)
* [Export/Import Services](./Export-Import-Services)
* [Pre‐Launch & Post‐Launch Actions](./Pre‐Launch-&-Post‐Launch-Actions)
* [Service Dependencies](./Service-Dependencies)
* [Monitoring & Health Checks](./Monitoring-&-Health-Checks)
* [Logging & Log Rotation](./Logging-&-Log-Rotation)
* [Examples & Recipes](./Examples-&-Recipes)
* [Comparison with Alternatives](./Comparison-with-Alternatives)
* [Servy vs FireDaemon](./Servy-vs-FireDaemon)
* [Security](./Security)
* [Architecture](./Architecture)
* [Building from Source](./Building-from-Source)
* [Troubleshooting](./Troubleshooting)
* [FAQ](./FAQ)
-->