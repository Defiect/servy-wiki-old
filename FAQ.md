# FAQ

**Q:** Why do I need admin privileges?  
**A:** Creating and controlling Windows services requires elevated permissions.

**Q:** Can I use Servy on Windows 7?  
**A:** Yes, use the .NET Framework 4.8 version.

**Q:** Where are logs stored?  
**A:** In the file paths you configure for stdout/stderr, with automatic rotation.

**Q:** What happens if the monitored process crashes?  
**A:** Servy executes the configured recovery action (restart service, restart process, restart computer, or none).
