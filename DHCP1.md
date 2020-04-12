# Initial System Configuration:

* Before opening the VM: 
     * In settings, change the network adapter 1 to the LAN connection
     * Power on and open the VM
     * In the machine, when prompted, change the administrator password for the Server Core machine
* Network Configuration (Static)
`sudo -i`
`nmcli con mod ens192 ipv4.addresses 172.16.1.10/24 ipv4.gateway 172.16.1.2`
`nmcli con mod ens192 ipv4.dns 172.16.1.12,172.16.1.13 ipv4.dns-search final.local`
`nmcli con mod ens192 ipv4.method manual`
`nmcli con up ens192`
`systemctl restart NetworkManager`
* Changing the Hostname 
     * `sudo -i`
     * `hostnamectl set-hostname dhcp1-final`
     * You will be prompted to restart
* Adding a Privileged User 
     * `sudo -i`
     * `useradd final`
     * `passwd final`
          * A new password will be requested; enter it and then re-enter
     * `usermod -aG wheel test`
* Disabling Root Login for SSH
###Login to test-hayley through PuTTy on mgmt01 with a normal account and enable root privileges
     * `sudo -i`
     * `vi /etc/ssh/sshd_config`
          * Find the line `#PermitRootLogin yes` and edit it so that there is no `#` and `yes` is replaced with `no`
               * Before (include image) 
               * After (include image) 
          * Save and exit the document with `:wq`
     * `systemctl restart sshd`

***
