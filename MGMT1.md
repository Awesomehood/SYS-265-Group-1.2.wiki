* Before opening the VM: 
     * In settings, change the network adapter 1 to the LAN connection
     * Power on and open the VM
     * Login as the Administrator; you will be prompted to change the password
* Network Configuration (Static)
     * Using sconfig from command prompt:
          * Make updates manual
          * IP address of 172.16.1.14
          * Gateway of 172.16.1.2
          * DNS of 172.16.1.12
          * Hostname should be mgmt1-final
          * Computer should auto-restart
* Domain Join
     * In powershell with admin priveleges, **after configuring ad1 and adding mgmt1 to the domain on it**, enter "add-computer –domainname "final.local" -restart"
          * Computer should auto-restart again, be sure to log back in through the domain (@hayley.local)
     * Under Manages -> Add Roles and Features -> Features -> Remote Server Administration, select File Services Tools, DNS Server Tools, DHCP Server Tools, and AD DS and AD LDS Tools (may restart afterwards)
     * Enter the command `Install-WindowsFeature RSAT-AD-Tools`
     * Enter the command `Install-WindowsFeature RSAT-DHCP`
     * Enter the command `Install-WindowsFeature RSAT-DNS-Server`
     * Enter the command `Install-WindowsFeature RSAT-File-Services`
     * Under the Server Manager Dashboard, add ad01 to the list of managed servers (listed as Step 3)