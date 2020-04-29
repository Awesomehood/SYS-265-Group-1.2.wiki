# Initial System Configuration:

* Before opening the VM: 
     * In settings, change the network adapter 1 to the LAN connection
     * Power on and open the VM
     * Login as the Administrator; you will be prompted to change the password
* Network Configuration (Static)
     * Using sconfig from command prompt:
          * Make updates manual
          * IP address of 172.16.1.14
          * Gateway of 172.16.1.2
          * DNS of 172.16.1.12,13
          * Hostname should be mgmt1-final
          * Computer should auto-restart
* Domain Join
     * In powershell with admin priveleges, **after configuring dc1 and adding mgmt1 to the domain on it**, enter "add-computer –domainname "final.local" -restart"
          * Computer should auto-restart again, be sure to log back in through the domain (@hayley.local)
* How to manage dc1/2 through Server 2019 GUI
open powershell
     * Login as the domain administrator
     * Enter the command `Install-WindowsFeature RSAT-AD-Tools`
     * Enter the command `Install-WindowsFeature RSAT-DHCP`
     * Enter the command `Install-WindowsFeature RSAT-DNS-Server`
     * Enter the command `Install-WindowsFeature RSAT-File-Services`
     * Under the Server Manager Dashboard, add dc1 and dc2 to the list of managed servers (listed as Step 3)
     * After doing so, there will be a hazard symbol next to the notifications icon. Click and and select the option to promote dc2-final to a domain controller
          * Add it to an existing domain
          * Add the domain user credentials and select "Next"
          * Add a password for recovery and select "Next"
          * Continue throughout the process with the defaults and install
     * Under Manage, select DNS
     * Under dc1-final--> Forward Lookup Zones, right click final.local and select "Properties"
     * Select the tab "Zone Transfers", check the box next to "Allow zone transfers", and select "To any server" underneath it. Select "Apply" and then "OK".
     * Repeat, but with dc1-final--> Reverse Lookup Zones instead
     * While still in DNS Manager, under dc2-final, right-click Reverse Lookup Zones and select New Zone
     * Select "Secondary Zone" and click "Next"
     * Select "IPv4 Reverse Lookup Zone" and click "Next"
     * Select "Network ID" and input "172.16.1"
     * Input "172.16.1.12", select "Next", and select "Finish"

***
# Domain Wallpapers
* Create a File Share where you will host the wallpaper so that everyone on the domain can access it and put your wallpaper image you want in it
* Open Group Policy Management
* Create a new Group Policy Object named something relevant like "Wallpapers"
* Edit the new Group Policy Object
* “User Configuration” -> “Policies” -> “Administrative Templates” -> “Desktop” -> “Desktop” -> “Desktop Wallpaper”
* Click Enable
* Wallpaper Name = File path of the image you put in the file share
* In command prompt or powershell, `gpupdate /force` on all the accounts
* sign out of all accounts, and then sign back on
* The Wallpaper should now be the one put in the file share
***
# Ansible Configuration - Node
* Login as Administrator on the final.local domain
* Open PowerShell as an Administrator and make sure you are in the Administrator's user directory
* Enter the following commands:
     * `wget https://raw.githubusercontent.com/ansible/ansible/devl/examples/scripts/ConfigureRemotingForAnsible.ps1n -outfile ansible.ps1`
          * `Check with ls .\ansible.ps1`
     * `Unblock-File .\ansible.ps1`
     * `.\ansible.ps1 -Verbose`

***

