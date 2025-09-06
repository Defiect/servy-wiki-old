Servy is available in two versions to support different Windows environments, ensuring maximum compatibility.

### Requirements

#### .NET 8.0 Version
- Recommended for modern systems and includes the latest features and performance enhancements.
- Published as a self-contained executable and does not require installing the .NET 8.0 Desktop Runtime separately.
- Supported OS: Windows 10, 11, or Windows Server (x64).

<!--
- If you choose to install or run the framework-dependent version, you must install the [.NET 8.0 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
-->

#### .NET Framework 4.8 Version
- For older systems that require .NET Framework support.
- Supported OS: Windows 7, 8, 10, 11, or Windows Server (x64).
- Requires installation of the [.NET Framework 4.8 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net48-web-installer).

**Administrator privileges are required** to install and manage Windows services.

## Download
[Download Latest Release](https://github.com/aelassas/servy/releases/latest)

## Installation Steps
1. Download the installer for your required runtime version.
2. Run the installer (you will be prompted for admin rights).
3. Launch Servy from the Start Menu or desktop shortcut.

## Silent Install

You can install Servy silently (without any UI) from an administrator command prompt using the following commands (PowerShell):

```powershell
# For .NET 8.0
& "servy-1.0-net8.0-x64-installer.exe" /VERYSILENT /NORESTART /SUPPRESSMSGBOXES

# For .NET Framework 4.8
& "servy-1.0-net48-x64-installer.exe" /VERYSILENT /NORESTART /SUPPRESSMSGBOXES
```

**Switches explained:**

| Switch | Description |
|--------|-------------|
| `/VERYSILENT` | Installs completely silently with no wizard or progress windows. |
| `/NORESTART` | Prevents automatic system restart after installation. |
| `/SUPPRESSMSGBOXES` | Suppresses all message boxes, including errors, during installation. |

## Silent Uninstall

You can uninstall Servy silently (without any UI) from an administrator command prompt using the following commands (PowerShell):
```powershell
# For .NET 8.0 and .NET Framework 4.8
& "C:\Program Files\Servy\unins000.exe" /VERYSILENT /NORESTART /SUPPRESSMSGBOXES
```

## Antivirus and Microsoft Defender Exclusion

To ensure smooth operation of the Servy Windows services, it is recommended to add the following folders to your Microsoft Defender or third-party antivirus exclusion list:
```
C:\ProgramData\Servy
C:\Program Files\Servy
```

This prevents antivirus software from interfering with the execution of service binaries managed by Servy.

