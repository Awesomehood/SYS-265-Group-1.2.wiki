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
          * `172.16.1.18`
          * `255.255.255.0`
          * `172.16.1.2`
     * Select "Set DNS Servers" (`2`) and input the following:
          * `172.16.1.12`
          * `172.16.1.13`
          * ENTER
     * Select "Return to Main Menu" (`4`)
     * Select "Windows Update Settings" (`5`)
          * `m`
     * Select "Computer Name" (`2`)
          * dfs2-final
          * Select "yes" when asked to restart to save these configs
     * Once Restarted, logon again and enter 'sconfig' and Select "Domain" (`1`)
          * `d`
          * `final.local`
          * Enter the credentials for the dc1 administrator account
          * Select "No"
          * Select "Yes"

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
