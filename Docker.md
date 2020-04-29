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
          * [Insert the code from here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/docker-50-cloud-init.yaml)
          * Should look something like [this](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/1#issue-598378493)
          * Save and exit with `:wq`
     * `netplan apply`
* Hostname Change
     * `hostnamectl set-hostname docker-final`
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
# Docker
`sudo apt update`

`sudo apt install apt-transport-https ca-certificiates curl software-properties-common`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`

`sudo apt update`

`apt-cache policy docker-ce`

`sudo apt install docker-ce`

### Test Docker

`sudo systemctl status docker`

`sudo usermod -aG docker desired_user`

`docker run hello-world`
###Docker Application: Redmine
* docker has to be installed on machine

* First make a directory for redmine

* `mkdir redmine` although mine somehow became ~/redmine so watch out

* `cd redmine`

* create and then configure the stack.yml file

* vim stack.yml

* my file [stack.yml ](https://github.com/Awesomehood/Tech_Journal/blob/master/stackyml)

* open up the fire wall

* `sudo ufw allow 8080/tcp`

* go to the redmine directory and compose the stack.yml file

* `docker-compose -f stack.yml up`

* then go to a browser and go to http://docker-final:8080 
***
# Ansible Configuration - Node
* Login as the newly created named sudo-user "final", but do not elevate to sudo
* Use the command sudo vi /etc/sudoers.d/sys265 and enter the code from [here](https://github.com/Awesomehood/SYS-265-Group-1.2/blob/master/sudoers.d.ansible)