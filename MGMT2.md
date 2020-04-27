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

***
### For the following instructions, you will want to use the code from [here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/inventory2.txt) to replace any previous code you may have had in inventory.txt. In additon to this, it is assumed that all of these commands are being made in the Ansible directory.

# Apache Ansible Installation - Linux
* `ansible-galaxy install geerlingguy.apache -p /roles`
* `vi roles/apache.yml` 
     * Insert code from [here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/apache.yml)
* `ansible-playbook -i inventory.txt roles/apache.yml`
* In a web browser, go to http://util-final.final.local to see if the installation was successful

# Adding Users - Linux
* `sudo apt install whois`
* `mkpasswd -m sha-512`
     * When prompted, enter the password you would like to encrypt
* `vi roles/linux_users.yml`
     * Insert code from [here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/linux_users.yml)
     * For the password entry, insert the output from the `mkpasswd` command (ex. `$xyaidsdew.`)
* `ansible-playbook linux_users.yml -i inventory.txt`

# Adding Domain Users - Windows
* `vi windows_users.yml`
     * Insert code from [here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/windows_users.yml)
* `ansible-playbook windows_users.yml -i inventory.txt --ask-pass`

# Yum Installation with Ansible
* `vi yum_example.yml`
     * Insert code from [here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/yum_example.yml)
* `ansible-playbook yum_example.yml -i inventory.txt`

# Apt Package Installation with Ansible
* `vi apt_example.yml`
     * Insert code from [here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/apt_example.yml)
* `ansible-playbook apt_example.yml -i inventory.txt`