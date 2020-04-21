# Initial System Configuration:

* Before opening the VM: 
     * In settings, change the network adapter 1 to the LAN connection
     * Power on and open the VM
     * Login as root with the usual Champlain password
* Network Configuration (Static)
     * `sudo -i`
     * `nmcli con mod ens192 ipv4.addresses 172.16.1.11/24 ipv4.gateway 172.16.1.2`
     * `nmcli con mod ens192 ipv4.dns 172.16.1.12,172.16.1.13 ipv4.dns-search final.local`
     * `nmcli con mod ens192 ipv4.method manual ipv6.method ignore autoconnect yes`
     * `nmcli con up ens192`
     * `systemctl restart NetworkManager`
* Changing the Hostname 
     * `sudo -i`
     * `hostnamectl set-hostname dhcp2-final`
* Adding a Privileged User 
     * `sudo -i`
     * `useradd final`
     * `passwd final`
          * A new password will be requested; enter it and then re-enter
     * `usermod -aG wheel final`
* Disabling Root Login for SSH
     * `sudo -i`
     * `vi /etc/ssh/sshd_config`
          * Find the line `#PermitRootLogin yes` and edit it so that there is no `#` and `yes` is replaced with `no`
               * [Before](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/3#issue-598394556) 
               * [After](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/4#issue-598394624) 
          * Save and exit the document with `:wq`
     * `systemctl restart sshd`
* Joining the Domain
     * `yum install dnf`
     * `dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation`
     * `realm join final.local -U Administrator`
          * enter the corresponding password
     * `systemctl restart sssd`

***
# DHCP Configuration

### On DHCP1
* Run the command sudo yum install dhcp
* Edit the new config file --> vi /etc/dhcp/dhcpd.conf
* Here is what [DHCP2](https://imgur.com/a/3Ek7Qyx) should look like 
* To start dhcp, enter systemctl start dhcpd 
* enter the command systemctl enable dhcpd to enable it at start
* enter firewall-cmd --add-service=dhcp --permanent
* firewall-cmd --reload
* firewall-cmd --list-all
### On W1
* Edit the IPv4 settings to obtain an IP address automatically and obtain a DNS server address automatically
* open PowerShell --> Enter ipconfig /release
* Enter ipconfig /renew
***
# Ansible Configuration - Node
* Login as the newly created named sudo-user "final", but do not elevate to sudo
* Use the command sudo vi /etc/sudoers.d/sys265 and enter the code from [here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/sudoers.d.ansible)