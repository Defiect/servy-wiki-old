# Architecture

Servy is composed of three main executables:

## Servy.exe
- WPF frontend using MVVM.
- Manages service configuration and user interaction.

## Servy.Service.exe
- Windows Service process.
- Runs the target executable, monitors health, applies recovery actions.

## Servy.Restarter.exe
- Small helper utility.
- Restarts a Windows service when triggered by Servy.Service.

These components work together to provide:
- Service lifecycle management
- Health monitoring
- Automatic recovery (process restart, service restart, or full system reboot)
