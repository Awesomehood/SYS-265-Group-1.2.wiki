# Initial System Configuration:

* Before opening the VM: 
     * In settings, change the network adapter 1 to the LAN connection
     * Power on and open the VM
* Startup
     * Login as champuser, which will use the typical Champlain password
     * Elevate to privileged user with `sudo -i`
* Network Configuration
     * `cp /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak`
     * `vi /etc/netplan/50-cloud-init.yaml`
          * [Insert the code from here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/mgmt2-50-cloud-init.yaml)
          * Should look something like [this](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/1#issue-598378493)
          * Save and exit with `:wq`
     * `netplan apply`
* Hostname Change
     * `hostnamectl set-hostname mgmt2-final`
     * `vi /etc/hosts` and change the old hostname to the new one (second line, will read `127.0.0.1   ubuntu`)
     * `vi /etc/cloud/cloud.cfg`
          * Search for `preserve_hostname` and change the value from `false` to `true`
          * Should look something like [this](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/2#issue-598378773)
          * Save and exit with `:wq`

* Adding a named sudo user 
     * `adduser final`
          * You will be asked a series of questions. The password is required and all other fields are optional.
          * Confirm that the information is correct by entering `Y`
     * `usermod -aG sudo final`

***

# Ansible Configuration - Controller
* Login as the newly created named sudo-user "final", but do not elevate to sudo
* Install Ansible with the following commands:
     * `sudo apt-add-repository ppa:ansible/ansible`
     * `sudo apt-get update`
     * `sudo apt-get install sshpass ansible -y`
     * `sudo apt-get install python-pip python-setuptools -y`
     * `sudo -H pip install wheel pywinrm pywinrm[kerberos]`
          * Note that nodes' passwords need to be the same for controller AND nodes
* Create an RSA keypair as the deployer user on controller with the command `ssh-keygen -t rsa`
     * Go with all defaults
     * Check with the command `eval $(ssh-agent)`
* Add lease time with the command `ssh-add -t 14400`
* Add this public key to the nodes with `ssh-copy-id final@hostname`
     * You should be able to access these accounts without the password with the command `ssh user@host`
* In the /home/final (or ~) directory, enter the commands:
     * `mkdir -p ansible/roles`
     * `cd ansible/`
     * `vi inventory.txt`
            * Enter the code from [here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/inventory1.txt)
* Once all systems have been configured, confirm basic Ansible connectivity with the following commands: 
     * For Linux: `ansible linux -m ping -i inventory.txt`
     * For Windows: `ansible windows -i inventory.txt -m win_ping --ask-pass`
     * For OpenBSD: `ansible openbsd -m ping -i inventory.txt`

***

# Apache Playbook Installation - Linux
* Add util-final to the apache role in inventory.txt
     * [Example](https://github.com/hfroio6/Tech_Journal/blob/master/inventory3.txt)
In the Ansible directory, enter the command ansible-galaxy install geerlingguy.apache -p roles/
In ansible1, enter the following commands to fulfill prerequisites:
     firewall-cmd --permanent --add-port=80/tcp
     reload firewall config: firewall-cmd --reload
     systemctl start httpd
In controller, create a playbook called apache.yml within the roles directory with the code from here(https://github.com/hfroio6/Tech_Journal/blob/master/apache.yml)
Execute the playbook with the command ansible-playbook -i inventory.txt roles.apache.yml
In a web browser, go to http://util-final.final.local to see if the installation is successful

***

# Playbook Installation - Windows
    Create a playbook called windows_software.yml within the roles directory with the code fromhere
        If you would like this to uninstall these programs instead, change the state to absent
    Execute the playbook with the command ansible-playbook -i inventory.txt roles/windows_playbook.yml --ask-pass
        You can check to see the installed packages on a Windows system with the command C:\ProgramData\chocolatey\bin\choco.exe list --local-only


Adding users
linux_users.yml
https://www.linuxsysadmins.com/ansible-playbook-to-create-users-and-groups/
https://viewsby.wordpress.com/2014/11/14/ansible-create-user-with-password-in-ubuntulinux/ -->password
https://docs.ansible.com/ansible/latest/modules/user_module.html
https://linuxhint.com/list_users_centos_7/
https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-a-centos-7-server
https://www.cyberciti.biz/faq/where-are-the-passwords-of-the-users-located-in-linux/
python -c 'import crypt; print crypt.crypt("redhat@1234567", "$1$joe$")'
ansible-playbook linux_users.yml -i inventory.txt

windows_users.yml
https://docs.ansible.com/ansible/latest/modules/win_user_module.html#win-user-module



https://docs.ansible.com/ansible/latest/modules/yum_module.html
https://docs.ansible.com/ansible/latest/modules/apt_module.html
