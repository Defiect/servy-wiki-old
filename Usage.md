1. Open **Servy** as administrator.
2. Fill in the service details:
   - **Service Name** – required
   - **Description** – optional
   - **Startup Type** – optional
   - **Process Path** – required (path to executable)
   - **Startup Directory** – optional (defaults to executable's directory)
   - **Process Parameters** – optional
   - **Process Priority** – optional
   - **Stdout/Stderr File Paths** – optional logging with size rotation
   - **Heartbeat Interval** – optional (default: 30s)
   - **Max Failed Checks** – optional (default: 3)
   - **Recovery Action** – optional (Restart Service, Restart Process, Restart Computer, None)
   - **Max Restart Attempts** – optional (default: 3)
3. Click **Install** to register the service.
4. Start/stop the service from Servy, `services.msc`, or any service manager.

