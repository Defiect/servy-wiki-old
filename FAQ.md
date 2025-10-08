#### Q: Is Servy the same as Windows Task Scheduler?  
**A:** Not exactly. Task Scheduler can start programs on specific triggers, like at logon or on a schedule, but it doesn't keep them running — if an app crashes, hangs, or exits, Task Scheduler won't restart it or monitor its health. Servy, on the other hand, runs any app as a real Windows service that starts automatically on boot, runs in the background without a user session, and continuously monitors the process to restart it if it stops. It also provides real-time CPU and RAM tracking, live log monitoring, health checks, log redirection, environment variables, pre-launch and post-launch hooks, service dependencies, and full control over startup type, priority, and working directory, turning any app into a robust, self-managing background service — something Task Scheduler isn't designed for.

#### Q: How does Servy compare to NSSM?  
**A:** Servy is more than just a service wrapper like NSSM. While NSSM can run executables as Windows services, Servy adds real-time monitoring, a GUI for managing services, log browsing with filtering, pre-launch scripts, retries, automatic recovery, notifications, and advanced lifecycle management. If you want a professional, all-in-one solution for managing Windows services reliably and efficiently, Servy is the better choice. For simple, lightweight service wrapping without monitoring or advanced features, NSSM may still be sufficient.

#### Q: How does Servy compare to WinSW?  
**A:** WinSW is a solid tool but lacks some flexibility. It doesn't have a graphical user interface and is primarily an XML-configured Windows service wrapper for running executables as services. While WinSW supports setting a working directory via its `<workingdirectory>` XML element, its health check and automatic recovery features are limited compared to Servy. WinSW's restart strategies rely mainly on exit codes or service failures but don't provide active health checks (like heartbeat monitoring) or advanced recovery options such as restarting the child process or the entire system after repeated failures. Servy adds more granular health monitoring, flexible recovery actions, and a modern UI for easier management, which WinSW lacks.

#### Q: How does Servy compare to Shawl?  
**A:** Servy and Shawl both let you run executables as Windows services, but they serve different needs. Shawl is a lightweight, minimal wrapper that works well if all you need is a simple way to install an app as a service. Servy, on the other hand, is aimed at more advanced use cases where reliability and manageability matter, offering a GUI for setup and monitoring, a CLI and a PowerShell module for automation, custom working directory support, logging with rotation, health checks, recovery and restart policies, as well as notifications and lifecycle management. In short, Shawl is best for simple scenarios, while Servy provides a more complete solution for professional environments.

#### Q: How does Servy compare to AlwaysUp?  
**A:** While both Servy and AlwaysUp let you run applications as Windows services, Servy offers several features AlwaysUp does not. Servy is open-source, supports pre-launch and post-launch scripts, has built-in health checks with auto-restart, and supports environment variable expansion. It provides real-time monitoring, notifications, and full lifecycle control, making it a flexible, automated, and developer-friendly alternative to AlwaysUp.

#### Q: Why do I need admin privileges?  
**A:** Creating and controlling Windows services requires elevated permissions.

#### Q: Is Servy compatible with older Windows versions?  
**A:** Yes, Servy supports Windows 7 and later, including all x64 Windows Server editions.

#### Q: Can I capture `stdout` and `stderr` logs?  
**A:** Yes, Servy can redirect `stdout/stderr` to log files with automatic rotation based on file size.

#### Q: What happens if the monitored process crashes?  
**A:** Servy executes the configured recovery action (restart service, restart process, restart computer, or none).

#### Q: What types of applications can Servy run as a service?  
**A:** Servy can run any executable, including Node.js, Python, .NET apps, batch scripts, and PowerShell scripts.

#### Q: How do I run scripts like batch or PowerShell with Servy?  
**A:** Run them via their interpreters (cmd.exe or powershell.exe) by specifying the interpreter as the executable and the script path as a parameter.

#### Q: Can I set a custom working directory?  
**A:** Yes, Servy allows you to specify the startup directory to avoid path issues common with Windows services.

#### Q: Does Servy support automatic restarts?  
**A:** Yes, it includes health checks and configurable automatic recovery and restart policies.

#### Q: Does Servy supports running a script on service failure?  
**A:** Yes, Servy provides a script or executable to run when the process fails to start. If health monitoring is disabled, the program will run when the process fails to start. If health monitoring is enabled, the program will only run after all configured recovery action retries have failed.


#### Q: What is the pre-launch hook in Servy?  
**A:** The pre-launch hook is an optional script or executable that runs before the main service process starts. It can be used to prepare the environment, validate dependencies, or perform setup tasks.

#### Q: What happens if the pre-launch hook fails?  
**A:** If the pre-launch hook exits with an error, Servy stops the service startup to prevent running the main process in an invalid state unless **Ignore Failure** option is enabled.

#### Q: Can I pass arguments and environment variables to the pre-launch process?  
**A:** Yes, you can configure both arguments and environment variables for the pre-launch process. Servy expands any environment variables before running the process.

#### Q: Is the pre-launch hook synchronous or asynchronous?  
**A:** The pre-launch hook runs synchronously. Servy waits for it to finish before starting the main process with a timeout.

#### Q: What is the post-launch hook in Servy?  
**A:** The post-launch hook is an optional script or executable that runs after the main service process has started successfully and survived the startup health check.

#### Q: When is the post-launch process executed?  
**A:** Servy waits for a configurable timeout (default 10 seconds) to ensure the main process does not exit prematurely. If the process remains alive, the post-launch action is executed asynchronously.

#### Q: What happens if the service stops while the post-launch process is waiting?  
**A:** Servy uses a cancellation token tied to the service lifecycle. If the service stops before the post-launch process runs, the wait is canceled and the post-launch process will not run.

#### Q: Can I pass arguments and environment variables to the post-launch process?
**A:** Yes, you can configure both arguments and working directory for the post-launch process. Environment variables are expanded before execution.

#### Q: Can I use post-launch for long-running scripts?
**A:** Yes, the post-launch process runs independently of the main service process.


#### Q: Can Servy send notifications or emails on service failures or restarts?  
**A:** Yes, Servy can generate notifications and send emails when an error occurs, helping you stay informed about service health without constantly checking logs.

#### Q: Does Servy support running services under custom user accounts?  
**A:** Yes, you can run a service under LocalSystem, gMSA, or any custom user account with the required permissions.

#### Q: Can I use Servy in automated deployments (CI/CD)?  
**A:** Absolutely. Servy provides a CLI and a PowerShell module, making it easy to script service installation and configuration as part of automated workflows.

#### Q: Is there a way to view service logs in real time?  
**A:** Yes, Servy Manager includes a log viewer with filtering and search, so you can quickly diagnose issues without leaving the app.

#### Q: How does Servy handle child processes?  
**A:** On .NET 8+, Servy can terminate the entire process tree when stopping or restarting a service. On .NET Framework 4.8, it uses WMI to recursively kill child processes.

#### Q: What happens if I uninstall Servy?  
**A:** Services installed with Servy remain registered in Windows until you explicitly uninstall them. You can remove them safely through Servy Manager or CLI.

#### Q: Does Servy support both console apps and GUI apps?  
**A:** Yes. While services usually run background tasks, Servy can also host GUI apps as services if needed, though GUI interaction will be limited in service contexts.

#### Q: How do I update a service's configuration?  
**A:** If a service is already installed, you can update its configuration—such as description, executable path, user account, and other options—through Servy Manager. Simply open the service's configuration, make your changes, and click Install to apply them. Finally, restart the service to ensure all changes take effect.
