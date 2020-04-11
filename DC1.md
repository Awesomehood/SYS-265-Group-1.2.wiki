* Before opening the VM: 
     * In settings, change the network adapter 1 to the LAN connection
     * Power on and open the VM
     * In the machine, when prompted, change the administrator password for the Server Core machine
* Network Configuration (Static)
     * Type in the command `sconfig`
     * Option 8 for network Settings
     * Select the number for the Network Adapter Index you want to use. All possible options will be displayed for you. In this case, we will select 1.
     * Select "Set Network Adapter Settings" (1) and input the following:
          * `s`
          * `172.16.1.12`
          * `255.255.255.0`
          * `172.16.1.2`
     * Select "Set DNS Servers" (`2`) and input the following:
          * `172.16.1.2`
          * ENTER
     * Select "Return to Main Menu" (`4`)
     * Select "Windows Update Settings" (`5`)
          * `m`
     * Select "Domain/Workgroup" (`1`)
          * `d`
          * `final.local`
     * Select "Computer Name" (`2`)
          * dc1-final
          * Select "yes" when asked to restart to save these configs
* Installing AD on Server Core
     * On the regular command line, enter the command `powershell` to invoke PowerShell
     * Enter the command `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
     * Enter the command `Install-WindowsFeature -Name DNS -IncludeManagementTools`
     * Enter the command `Install-ADDSForest -DomainName final.local`
          * go with the defaults for the install prompts
          * Enter the password when requested
          * When asked to continue, enter `y`
     * The system will reboot
* Adding Forward Lookup Zones
     * In PowerShell, enter the command 'Add-DnsServerResourceRecordA -Name 'w1-test' -ZoneName 'final.local' -IPv4Address 172.16.1.100'
          * Be sure to do this with every computer on your network, including the one you are on now, the only difference being the `-Name` and the `-IPv4Address`

* Reverse Lookup Zones
     * In PowerShell, enter the command `Add-DnsServerPrimaryZone -NetworkID “172.16.1.0/24” -ReplicationScope “Domain”`
     * In PowerShell, enter the command `Add-DnsServerResourceRecordPTR -PtrDomainName "1.16.172.in-addr.arpa" -Name '172.16.1.100' -ZoneName 'final.local'`
          * Be sure to do this with every computer on your network, including the one you are on now, the only difference being the `-Name`
* Adding Computers to the Domain
     * For each computer, on the regular command line, enter `net computer \\computer-hostname /add`
          * Be sure to do this with every computer on your network
     * For instance, if you wanted to add the computer named w1-final, you would enter `net computer \\w1-final /add`
* Adding Domain Users
     * You will need to create two new users: one named "final.project", and the other named "final.project-adm"
     * In PowerShell, enter the command 'New-ADUser -Name final.project -AccountPassword(Read-Host  -AsSecureString "AccountPassword") -PassThru | Enable-ADAccount
          * You will be asked to input the desired password after entering this command
     * In PowerShell, enter the command `ADD-ADGroupMember -Identity "Domain Admins" -Members "final.project-adm"`