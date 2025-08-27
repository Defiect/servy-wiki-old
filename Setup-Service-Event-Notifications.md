# Servy Service Event Notifications

Servy can notify users when a managed service fails by showing **Windows toast notifications**. This allows users to be immediately aware of service failures without constantly monitoring the application.

## Requirements

- Windows 10 or 11  
- User must be **logged in** for toast notifications to appear  
- Servy must be installed  
- PowerShell execution policy allows running scripts (`RemoteSigned` or `Bypass`)  

## Setup Notifications via Task Scheduler

1. Install Servy as usual  
1. Ensure the notification script exists:  
   ```
   C:\Program Files\Servy\taskschd\ServyFailureNotification.ps1
   ```
   This script shows toast notifications for service failures  
1. Import the Scheduled Task:  
   - Open Task Scheduler  
   - Click **Import Task…** 
   - Select: 
   ```
   C:\Program Files\Servy\taskschd\ServyFailureNotification.xml
   ```
1. Verify the Task:  
   - It triggers on any **Servy Error event** (Level=2) in the Application log  

Once configured, whenever Servy writes an Error event to the Application log, Windows will trigger the task and the user will see a toast notification.

## Manual Notification (Optional)

You can also run the notification script manually in a PowerShell window:

`C:\Program Files\Servy\taskschd\Show-ServiceFailure.ps1`

The script will automatically detect the **latest Servy error event** and show a toast with the **service name** and **error message**.

## Email Notifications (Optional)

For environments where users may not be logged in, Servy can be configured to send **email notifications** on service failures:  

- This requires setting up SMTP settings in Servy  
- Email notifications are reliable even when no user is logged in  

To setup email notifications in case of service failures, proceed as follows:

1. Install Servy as usual  
1. Ensure the email notification script exists and configure your SMTP settings:  
   ```
   C:\Program Files\Servy\taskschd\ServyFailureEmail.ps1
   ```
   This script sends an email in case of service failures.
   To configure your SMTP settings, open this script file, set your SMTP settings:
   ```powershell
    # Configure your SMTP settings
    $smtpServer = "smtp.example.com"
    $smtpPort   = 587
    $smtpUser   = "username@example.com"
    $smtpPass   = "password"
    $from       = "ServyNotifications@example.com"
    $to         = "admin@example.com"
   ```
   Make sure your SMTP settings are working, save and close the script file.
1. Import the Scheduled Task:  
   - Open Task Scheduler  
   - Click **Import Task…** 
   - Select: 
   ```
   C:\Program Files\Servy\taskschd\ServyFailureEmail.xml
   ```
1. Verify the Task:  
   - It triggers on any **Servy Error event** (Level=2) in the Application log  
1. Configure 


Once configured, whenever Servy writes an Error event to the Application log, Windows will trigger the task and the user will see a toast notification.

## Limitations

- Interactive session required: Toast notifications only appear if the user is logged in  
- Task Scheduler: Must be set to “Run only when user is logged on”  
- Event Log dependency: Notifications trigger only on Servy Error events (Level=2) written to the Application log  

## Tips

- You can **customize the toast script** if you want different titles or messages  
- Keep the PowerShell script path consistent with the Scheduled Task  
- Combine with email notifications for maximum reliability
