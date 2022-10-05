1. Run the following scripts:
```
    c:\lansa\scripts\activate-all-licenses.ps1 Administrator 
    c:\lansa\scripts\activate-all-licenses.ps1 PCXUSER2
```
2. The new VM needs to be added as a new firewall rule to the SQLAZURE database. Manually this can be done by connecting from the VM through SSMS. It will prompt to add a firewall rule. In the template script it will need to add the firewall rule.
2. And VPN needs to be setup to run automatically. Edit the Scheduled job "VPN and Server Mappings" and...
   1. Change the path of the task to run to the current Administrator's Desktop.
   2. Change the working directory of the task to the current Administrator's Desktop. There Administrator's home directory is suffixed with the workstation name as in `c:\users\administrator.EC2AMAZ-MKJ8PES`
   2. Now run the job to set up the VPN and create the shares (MUST WAIT UNTIL PC IS FULLY INITIALISED otherwise script timing will not be correct.)
3. The following is not required at the moment. (Only required if tests written for VL Web and WAMs)
   1. Add `PCXUSER2` to SQL Server as a trusted user. E.g.
`create login [EC2AMAZ-MKJ8PES\PCXUSER2] from windows`
   2. Change Server Role of this user to sysadmin.
    `ALTER SERVER ROLE [sysadmin] ADD MEMBER [EC2AMAZ-MKJ8PES\PCXUSER2]`

The domain will change. Its the Hostname on the desktop in the top right hand corner of the screen.

