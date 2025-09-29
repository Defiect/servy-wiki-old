Servy provides a modern and intuitive interface to run any app as a native windows service with powerful configuration and management options.

Below are screenshots that showcase the key parts of the GUI, Manager, and CLI/PowerShell integration.

## Servy

### Service details

This tab lets you configure the main service properties such as name, description, executable path, startup directory, and startup type.

<img alt="servy-config-main" src="https://github.com/user-attachments/assets/cdf1f555-44e0-4f88-a494-b68641f4238c" />  

### Recovery

Here you can set up recovery actions (restart, stop, or run a failure program) to automatically handle process crashes and failed health checks.

<img alt="servy-config-recovery" src="https://github.com/user-attachments/assets/24174f43-b3d5-4ed1-9364-1c2c67a88b20" />  

### Advanced

The advanced tab provides additional configuration options such as environment variables and service dependencies.

<img alt="servy-config-advanced" src="https://github.com/user-attachments/assets/e71363b7-a3c8-423e-9ae4-76986a03c48a" />  

### Log On

This tab allows you to configure the service account, including support for local accounts, domain accounts, and gMSA accounts.

Servy securely encrypts stored passwords using AES encryption. For more info, check [Security](https://github.com/aelassas/servy/wiki/Security) page.

<img alt="servy-config-logon" src="https://github.com/user-attachments/assets/e201e350-5acf-45f5-a650-9fd6801c94b1" />  

### Pre-Launch

Configure an optional pre-launch program that runs before the main service process starts. This can be used to prepare the environment, set up dependencies, or run initialization scripts.

<img alt="servy-config-pre-launch" src="https://github.com/user-attachments/assets/42398c28-9a17-4410-9588-3ee701d1a257" />  

### Post-Launch

Configure an optional post-launch program that runs after the process starts successfully.

<img alt="servy-config-post-launch" src="https://github.com/user-attachments/assets/c5b83f80-d2aa-428a-bbfc-8c4a015a3525" />

## Manager

### Services

The Manager provides a central place to view all installed services, their status, CPU & RAM usage in real time, and quick actions (start, stop, restart, edit, copy PID).

<img alt="servy-gui-services" src="https://github.com/user-attachments/assets/bed472ea-35b5-4b78-9f19-3377f2a73342" />

<!--
<img alt="servy-manager-services" src="https://github.com/user-attachments/assets/9f4f6e07-e281-4259-90a4-ce9c7ac23293" />  
-->
### Logs

The built-in log viewer allows you to inspect real-time logs directly from the GUI.

<img alt="servy-manager-logs" src="https://github.com/user-attachments/assets/f925182b-fc1e-4334-b19d-b368f11713b2" />  



## CLI / PowerShell

Servy also comes with a PowerShell module and CLI commands, enabling full automation and integration into CI/CD pipelines.

### CLI

<img alt="servy-cli" src="https://github.com/user-attachments/assets/b4b6467f-a971-489e-99bb-d0acf561a077" />  

### PowerShell

<img alt="servy-powershell" src="https://github.com/user-attachments/assets/5f4a3a21-330c-4b54-8982-c28dd9500e12" />



