## Common Issues

**Service won't start**  
- Verify the executable path is correct.  
- Ensure the working directory is set if the app relies on relative paths.
- Open Servy Manager, and check logs.

**"Access Denied" errors**  
- Run Servy as administrator.

**Logs not appearing**  
- Check that stdout/stderr paths are writable and not blocked by antivirus.

**Health checks failing too soon**  
- Increase the heartbeat interval or max failed checks.
