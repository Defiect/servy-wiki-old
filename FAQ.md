**Q: Why do I need admin privileges?**  
**A:** Creating and controlling Windows services requires elevated permissions.

**Q: Is Servy compatible with older Windows versions?**  
**A:** Servy supports Windows 7 and later, including all x64 Windows Server editions.

**Q: Can I capture stdout and stderr logs?**  
**A:** Yes, Servy can redirect stdout/stderr to log files with automatic rotation based on file size.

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

