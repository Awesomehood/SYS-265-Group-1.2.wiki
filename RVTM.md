# Requirements Verification Traceability Matrix
## SYS265 Group 1.2 Final Project
1. Hayley Froio
     1. **Requirement/POC:** Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.
     2. **Test:** I will log in to each of these systems when either DC1 is powered off as a domain user. In the command prompt, I will execute the commands `whoami`, `hostname`, and then ping the hostname of the powered off domain controller. 
     3. **Expected Results:** Each system will show the domain username, the system the user is logged onto, and the ping will fail.
          1. [Part 1](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/35)
          2. [Part 2](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/34)
          3. [Part 3](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/33)
     4. **Actual Results:** See [video](https://drive.google.com/file/d/1sWuiGwDW0xdGqlqykdVh2D1ta6vYwApV/view?usp=sharing)
     5. **Pass/Fail:** Pass
2. William Atwood
     1. **Requirement/POC:** DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.
     2. **Test:** I will turn off DHCP1 and run ipconfig/release and /renew 
     3. **Expected Results:** I should get a new IP in the 101-150 range
     4. **Actual Results:** I got a new IP in the 101-150 range ([See video](https://drive.google.com/file/d/1i0E8BtQOiHZozzOlo_JR5W630ebLPEXp/view?usp=sharing)
     5. **Pass/Fail:** Pass
3. Hayley Froio
     1. **Requirement/POC:** MGMT2 will be an Ansible controller system that can control your entire domain ), with the exception of Windows workstations. You should be able to run interactive commands against all these systems.
     2. **Test:** I will ping all Windows machines through Ansible with the command `ansible windows -i inventory.txt -m win_ping --ask-pass`, and then ping all Linux machines through Ansible with the command `ansible linux -m ping -i inventory.txt`.
     3. **Expected Results:** All pings will be properly sent and received, giving a SUCCESS notification.
          1. [Part 1](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/18)
          2. [Part 2](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/19)
     4. **Actual Results:** See [video](https://drive.google.com/file/d/1i0E8BtQOiHZozzOlo_JR5W630ebLPEXp/view?usp=sharing)
     5. **Pass/Fail:** Pass
4. Hayley Froio
     1. **Requirement/POC:** Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook.
     2. **Test:** I will execute an Apache playbook with the command `ansible-playbook -i inventory.txt roles/apache.yml`, and view the installation in a browser at http://util-final.final.local.
     3. **Expected Results:** The browser will display the default Apache webpage when I navigate to http://util-final.final.local.
          1. [Part 1](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/15)
          2. [Part 2](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/14)
          3. [Part 3](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/13)
     4. **Actual Results:** See [video](https://drive.google.com/file/d/17Ttqr66ZQdcYzVhRtwUZMqwRhG170wpj/view?usp=sharing)
     5. **Pass/Fail:** Pass
5. Hayley Froio
     1. **Requirement/POC:** MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all windows systems to the domain and at least one of your Linux systems.
     2. **Test:** I will log in as a domain user in each of the systems, and execute the `whoami` and `hostname` commands in the command line. 
     3. **Expected Results:** Each system will show the domain username and the system the user is logged onto.
          1. [Part 1](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/12)
          2. [Part 2](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/11)
          3. [Part 3](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/10)
          4. [Part 4](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/9)
          5. [Part 5](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/8)
          6. [Part 6](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/7)
          7. [Part 7](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/6)
          8. [Part 8](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/5)
     4. **Actual Results:** See [video](https://drive.google.com/file/d/1sWuiGwDW0xdGqlqykdVh2D1ta6vYwApV/view?usp=sharing)
     5. **Pass/Fail:** Pass
6. William Atwood
     1. **Requirement/POC:** Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).
     2. **Test:** I will log in as user Deployer which was added to the AD security Group linux-admins
     3. **Expected Results:** There will be a successful log in and elevation to root
     4. **Actual Results:** I logged in as deployer and then put sudo -i in there and it worked
     5. **Pass/Fail:** Pass 
7. William Atwood 
     1. **Requirement/POC:** Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)
     2. **Test:** I will show the result of the application Redmine running on docker by going to the web console it is hosting on http://docker-final:8080 and that docker is installed and running
     3. **Expected Results:** We should have no problem connecting and browesing around the web console and docker should be shown to be working and installed
     4. **Actual Results:** We had no problem connecting and browseing around thew web console and docker was indeed running and installed
     5. **Pass/Fail:** Pass 
8. William Atwood
     1. **Requirement/POC:** Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
9. William Atwood
     1. **Requirement/POC:** Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
10. William Atwood
     1. **Requirement/POC:** Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
11. Hayley Froio
     1. **Requirement/POC:** Use Ansible to install an apt-package.
     2. **Test:** I will execute the playbook with the command `ansible-playbook -i inventory.txt roles/apt_example.yml`. Afterwards, I will attempt to install both of the programs included in it on docker-final with the commands `sudo apt install apache2` and `sudo apt install mariadb-server`.
     3. **Expected Results:** The playbook will install successfully and the attempted manual installations will return that the programs have already been installed.
          1. [Part 1](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/22)
          2. [Part 2](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/21)
          3. [Part 3](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/20)
     4. **Actual Results:** See [video](https://drive.google.com/file/d/17Ttqr66ZQdcYzVhRtwUZMqwRhG170wpj/view?usp=sharing)
     5. **Pass/Fail:** Pass
12. Hayley Froio
     1. **Requirement/POC:** Use Ansible to install a yum package.
     2. **Test:** I will execute the playbook with the command `ansible-playbook -i inventory.txt roles/yum_example.yml`. Afterwards, I will attempt to install both of the programs included in it on dhcp1-final with the commands `sudo yum install httpd` and `sudo yum install mariadb-server`.
     3. **Expected Results:** The playbook will install successfully and the attempted manual installations will return that the programs have already been installed.
          1. [Part 1](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/23)
          2. [Part 2](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/24)
          3. [Part 3](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/25)
     4. **Actual Results:** See [video](https://drive.google.com/file/d/17Ttqr66ZQdcYzVhRtwUZMqwRhG170wpj/view?usp=sharing)
     5. **Pass/Fail:** Pass
13. Hayley Froio
     1. **Requirement/POC:** Use Ansible to add a new Linux local user can be an SSH user or one with a password.
     2. **Test:** I will execute the playbook with the command `ansible-playbook -i inventory.txt roles/linux_user.yml`. Afterwards, I will attempt to login as the new user on dhcp1-final with the password and use the command `cat /etc/shadow` to view the new user entry.
     3. **Expected Results:** The playbook will be successful and the new user Joe can login with a password on DHCP1.
          1. [Part 1](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/32)
          2. [Part 2](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/31)
          3. [Part 3](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/30)
     4. **Actual Results:** See [video](https://drive.google.com/file/d/17Ttqr66ZQdcYzVhRtwUZMqwRhG170wpj/view?usp=sharing)
     5. **Pass/Fail:** Pass
14. Hayley Froio
     1. **Requirement/POC:** Use Ansible to add a new Windows domain user.
     2. **Test:** I will execute the playbook with the command `ansible-playbook -i inventory.txt roles/windows_user.yml --ask-pass`. Afterwards, I will attempt to login as the new user on any system within the final.local domain.
     3. **Expected Results:** The playbook will be successful and the new user Joe can login to any system within the final.local domain.
          1. [Part 1](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/26)
          2. [Part 2](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/27)
          3. [Part 3](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/28)
          4. [Part 4](https://github.com/Awesomehood/SYS-265-Group-1.2/issues/29)
     4. **Actual Results:** See [video](https://drive.google.com/file/d/17Ttqr66ZQdcYzVhRtwUZMqwRhG170wpj/view?usp=sharing)
     5. **Pass/Fail:** Pass