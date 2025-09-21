**Q: How does Servy compare to NSSM?**  
**A:** Servy is more than just a service wrapper like NSSM. While NSSM can run executables as Windows services, Servy adds real-time monitoring, a GUI for managing services, log browsing with filtering, pre-launch scripts, retries, automatic recovery, notifications, and advanced lifecycle management. If you want a professional, all-in-one solution for managing Windows services reliably and efficiently, Servy is the better choice. For simple, lightweight service wrapping without monitoring or advanced features, NSSM may still be sufficient.

**Q: How does Servy compare to WinSW?**  
**A:** WinSW is a solid tool but lacks some flexibility. It doesn't have a graphical user interface and is primarily an XML-configured Windows service wrapper for running executables as services. While WinSW supports setting a working directory via its `<workingdirectory>` XML element, its health check and automatic recovery features are limited compared to Servy. WinSW's restart strategies rely mainly on exit codes or service failures but don't provide active health checks (like heartbeat monitoring) or advanced recovery options such as restarting the child process or the entire system after repeated failures. Servy adds more granular health monitoring, flexible recovery actions, and a modern UI for easier management, which WinSW lacks.

**Q: How does Servy compare to Shawl?**  
**A:** Servy and Shawl both let you run executables as Windows services, but they serve different needs. Shawl is a lightweight, minimal wrapper that works well if all you need is a simple way to install an app as a service. Servy, on the other hand, is aimed at more advanced use cases where reliability and manageability matter, offering a GUI for setup and monitoring, a CLI and a PowerShell module for automation, custom working directory support, logging with rotation, health checks, recovery and restart policies, as well as notifications and lifecycle management. In short, Shawl is best for simple scenarios, while Servy provides a more complete solution for professional environments.

**Q: Why do I need admin privileges?**  
**A:** Creating and controlling Windows services requires elevated permissions.

**Q: Is Servy compatible with older Windows versions?**  
**A:** Yes, Servy supports Windows 7 and later, including all x64 Windows Server editions.

**Q: Can I capture `stdout` and `stderr` logs?**  
**A:** Yes, Servy can redirect `stdout/stderr` to log files with automatic rotation based on file size.

**Q: What happens if the monitored process crashes?**  
**A:** Servy executes the configured recovery action (restart service, restart process, restart computer, or none).

**Q: What types of applications can Servy run as a service?**  
**A:** Servy can run any executable, including Node.js, Python, .NET apps, batch scripts, and PowerShell scripts.

**Q: How do I run scripts like batch or PowerShell with Servy?**  
**A:** Run them via their interpreters (cmd.exe or powershell.exe) by specifying the interpreter as the executable and the script path as a parameter.

**Q: Can I set a custom working directory?**  
**A:** Yes, Servy allows you to specify the startup directory to avoid path issues common with Windows services.

**Q: Does Servy support automatic restarts?**  
**A:** Yes, it includes health checks and configurable automatic recovery and restart policies.

**Q: Does Servy supports running a script on service failure?**  
**A:** Yes, Servy provides a script or executable to run when the process fails to start. If health monitoring is disabled, the program will run when the process fails to start. If health monitoring is enabled, the program will only run after all configured recovery action retries have failed.

**Q: Can Servy send notifications or emails on service failures or restarts?**  
**A:** Yes, Servy can generate notifications and send emails when an error occurs, helping you stay informed about service health without constantly checking logs.

**Q: Does Servy support running services under custom user accounts?**  
**A:** Yes, you can run a service under LocalSystem, gMSA, or any custom user account with the required permissions.

**Q: Can I use Servy in automated deployments (CI/CD)?**  
**A:** Absolutely. Servy provides a CLI and a PowerShell module, making it easy to script service installation and configuration as part of automated workflows.

**Q: Is there a way to view service logs in real time?**  
**A:** Yes, Servy Manager includes a log viewer with filtering and search, so you can quickly diagnose issues without leaving the app.

**Q: How does Servy handle child processes?**  
**A:** On .NET 8+, Servy can terminate the entire process tree when stopping or restarting a service. On .NET Framework 4.8, it uses WMI to recursively kill child processes.

**Q: What happens if I uninstall Servy?**  
**A:** Services installed with Servy remain registered in Windows until you explicitly uninstall them. You can remove them safely through Servy Manager or CLI.

**Q: Does Servy support both console apps and GUI apps?**  
**A:** Yes. While services usually run background tasks, Servy can also host GUI apps as services if needed, though GUI interaction will be limited in service contexts.

**Q: How do I update a service's configuration?**  
**A:** If a service is already installed, you can update its configuration—such as description, executable path, user account, and other options—through Servy Manager. Simply open the service's configuration, make your changes, and click Install to apply them. Finally, restart the service to ensure all changes take effect.
