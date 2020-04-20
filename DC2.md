# Initial System Configuration:

* Before opening the VM: 
     * In settings, change the network adapter 1 to the LAN connection
     * Power on and open the VM
     * In the machine, when prompted, change the administrator password for the Server Core machine
* Network Configuration (Static)
     * Type in the command `sconfig`
     * Option 8 for Network Settings
     * Select the number for the Network Adapter Index you want to use. All possible options will be displayed for you. In this case, we will select 1.
     * Select "Set Network Adapter Settings" (1) and input the following:
          * `s`
          * `172.16.1.13`
          * `255.255.255.0`
          * `172.16.1.2`
     * Select "Return to Main Menu" (`4`)
     * Select "Windows Update Settings" (`5`)
          * `m`
     * Select "Computer Name" (`2`)
          * dc2-final
          * Select "yes" when asked to restart to save these configs
     * Select "Set DNS Servers" (`2`) and input the following:
          * `172.16.1.12`
          * ENTER
          * Select "yes" when asked to restart to save these configs
* Installing AD and the Secondary Zone on Server Core
     * On the regular command line, enter the command `powershell` to invoke PowerShell
     * Enter the command `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
     * Enter the command `Install-WindowsFeature -Name DNS -IncludeManagementTools`
     * **Note:** the following must be done **ONLY** after completing the initial configuration section of mgmt1-final
          * Enter the command `Add-DnsServerSecondaryZone -MasterServers "172.16.1.12" -Name final.local -ZoneFile final.local`
          * Enter the command `Start-DnsServerZoneTransfer -Name "final.local"`

***

# Ansible Configuration - Node
* Login as Administrator on the final.local domain
* Enter the following commands:
     * `powershell`
     * `wget https://raw.githubusercontent.com/ansible/ansible/devl/examples/scripts/ConfigureRemotingForAnsible.ps1n -outfile ansible.ps1`
          * `Check with ls .\ansible.ps1`
     * `Unblock-File .\ansible.ps1`
     * `.\ansible.ps1 -Verbose`

***
