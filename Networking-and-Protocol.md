# SSL & TLS
To check your device SSL & TLS setting, enable/disable SSL & TLS  
You may reference to the PowerShell script [Check_And_Toggle_SSL_TLS_Protocol.ps1](Network_Protocol/Check_And_Toggle_SSL_TLS_Protocol.ps1)  
The script provided a simple GUI to easy checking and update  

# SSL connection check
To check if the SSL connection is available between your device and other device (like your database server)  
You may reference to the PowerShell script [Test_SSL_Connection.ps1](Network_Protocol/Test_SSL_Connection.ps1)  
Update Line 2 & 3 with your server information before execute  
``` PowerShell
# Replace with you server/domain/IP address
$server = "SERVER_NAME"
# Replace with the port you would like to connect
$port = 11433
```

