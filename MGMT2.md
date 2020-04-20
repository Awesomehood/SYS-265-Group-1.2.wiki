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

Ansible Configuration
specify in all system configs to create a user named final and share the same pass
Install Ansible with the following commands as named user:
    sudo apt-add-repository ppa:ansible/ansible
    sudo apt-get update
    sudo apt-get install sshpass ansible -y
    sudo apt-get install python-pip python-setuptools -y
    sudo -H pip install wheel pywinrm pywinrm[kerberos]
note that sudo passwords need to be the same for controller AND nodes

Make deployer users sudo users on ansible1 and ansible2 specifically so they can elevate to root without a password
    Use the command sudo vi /etc/sudoers.d/sys265 and enter the code from here(https://github.com/hfroio6/Tech_Journal/blob/master/sudoers.d/sys265%20-%20Ansible)
    be sure to enter a passphraae
    This must be done on each Ansible machine
Create an RSA keypair as the deployer user on controller with the command ssh-keygen -t rsa
    do not enter a passphrase for rsa gen; go with all defaults
    Check with the command eval $(ssh-agent)
    Add lease time with the command ssh-add -t 14400
Add deployer@controller's public key to the deployer accounts on ansible1 and ansible2
    ssh-copy-id final@util-final
add ssh id to all systems except for W1+2
You should be able to access these accounts without the password with the command ssh user@host

As final in controller's /home/final (or ~) directory, enter the commands:
    mkdir -p ansible/roles
    cd ansible/
    vi inventory.txt
        Enter the code from here(https://github.com/hfroio6/Tech_Journal/blob/master/inventory1.txt)
Confirm basic Ansible connectivity with the command ansible all -m ping -i inventory.txt
Try operating system commands like ansible all -a id -i inventory.txt

Apache playbook installation:
    Add the ansible1 user to the apache role in inventory.txt
        Example(https://github.com/hfroio6/Tech_Journal/blob/master/inventory3.txt)
    In the Ansible directory, enter the command ansible-galaxy install geerlingguy.apache -p roles/
    In ansible1, enter the following commands to fulfill prerequisites:
        firewall-cmd --permanent --add-port=80/tcp
        reload firewall config: firewall-cmd --reload
        systemctl start httpd
    In controller, create a playbook called apache.yml within the roles directory with the code from here(https://github.com/hfroio6/Tech_Journal/blob/master/apache.yml)
    Execute the playbook with the command ansible-playbook -i inventory.txt roles.apache.yml
    In a web browser, go to http://util-final.final.local to see if the installation is successful

Apache playbook installation:
    Add the ansible1 user to the apache role in inventory.txt
        Example(https://github.com/hfroio6/Tech_Journal/blob/master/inventory3.txt)
    In the Ansible directory, enter the command ansible-galaxy install geerlingguy.apache -p roles/
    In ansible1, enter the following commands to fulfill prerequisites:
        firewall-cmd --permanent --add-port=80/tcp
        reload firewall config: firewall-cmd --reload
        systemctl start httpd
    In controller, create a playbook called apache.yml within the roles directory with the code from here(https://github.com/hfroio6/Tech_Journal/blob/master/apache.yml) --  make sure there are spaces after the : for vhosts
    Execute the playbook with the command ansible-playbook -i inventory.txt roles/apache.yml
    In a web browser, go to http://util-final.final.local to see if the installation is successful

Windows Automation:
    In mgmt01, run PowerShell as domain admin, cd to your admin user directory, and enter the following commands
        wget https://raw.githubusercontent.com/ansible/ansible/devl/examples/scripts/ConfigureRemotingForAnsible.ps1n -outfile ansible.ps1
            Check with ls .\ansible.ps1
        Unblock-File .\ansible.ps1
        .\ansible.ps1 -Verbose
            This step will take a few minutes
    Update your inventory file to add a new group called windows with mgmt01-yourname as the host in that group, and include the variables associated with that group [windows:vars]
        Use the code from here
    From controller, test the connection with the command ansible windows -i inventory.txt win_ping --ask-pass
        Be sure to use the mgmt01 user's password
    Create a playbook called windows_software.yml within the roles directory with the code fromhere
        If you would like this to uninstall these programs instead, change the state to absent
    Execute the playbook with the command ansible-playbook -i inventory.txt roles/windows_playbook.yml --ask-pass
        You can check to see the installed packages on a Windows system with the command C:\ProgramData\chocolatey\bin\choco.exe list --local-only


Adding users
linux_users.yml
https://www.linuxsysadmins.com/ansible-playbook-to-create-users-and-groups/
https://viewsby.wordpress.com/2014/11/14/ansible-create-user-with-password-in-ubuntulinux/ -->password
https://docs.ansible.com/ansible/latest/modules/user_module.html

windows_users.yml
https://docs.ansible.com/ansible/latest/modules/win_user_module.html#win-user-module

firewall:
https://docs.netgate.com/pfsense/en/latest/book/openvpn/configuring-users.html