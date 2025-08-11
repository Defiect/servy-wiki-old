
## Running an Executable as a Service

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
   - **Environment Variables** – optional (Environment variables for the process. Enter variables in the format `varName=varValue`, one per line or separated by semicolons. Use `\=` to escape `=` and `\;` to escape `;`. To include a literal backslash before `=` or `;`, use double backslashes `\\`.)
   - **Service Dependencies** - optional (One or more Windows service names (not display names) that this service depends on. Enter each service name on a new line or separate them with semicolons (;).)
   - **User Account** - optional (The account under which the service will run, e.g. `.\username` or `DOMAIN\username`)
   - **Password** - optional (Password for the specified account)
3. Click **Install** to register the service.
4. Start/Stop/Restart the service from Servy, `services.msc`, or any service manager.

## Managing Services
- **Start/Stop/Restart** the service from the UI or Windows Services tool.
- **Install/Uninstall** the service from the UI
- Real-time monitoring of status and logs.