# Notes
_Only contains random notes i used during the dev_

## Send a mail via Powershell
C:\> $PSEmailServer = "localhost"  
C:\> Send-MailMessage -From "reports@exchangeserverpro.net" -To "administrator@exchangeserverpro.net" -Subject "Test email" -Body "This is a test email" -Port 2500
