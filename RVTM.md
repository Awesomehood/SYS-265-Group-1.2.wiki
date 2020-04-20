# Requirements Verification Traceability Matrix
## SYS265 Group 1.2 Final Project
1. Hayley Froio
     1. **Requirement/POC:** Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.
     2. **Test:** I will log in to each of these systems when either DC1 is powered off as a domain user. In the command prompt, I will execute the commands `whoami`, `hostname`, and then ping the IP address of the powered off domain controller. 
     3. **Expected Results:** Each system will show the domain username, the system the user is logged onto, and the ping will fail.
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
2. First Lastname
     1. **Requirement/POC:** DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
3. Hayley Froio
     1. **Requirement/POC:** MGMT2 will be an Ansible controller system that can control your entire domain (including the firewall), with the exception of Windows workstations. You should be able to run interactive commands against all these systems.
     2. **Test:** Detailed steps of how you will test this; ansible windows -i inventory.txt -m win_ping --ask-pass ; ansible linux -m ping -i inventory.txt ; ansible openbsd -m ping -i inventory.txt
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
4. Hayley Froio
     1. **Requirement/POC:** Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook.
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
5. Hayley Froio
     1. **Requirement/POC:** MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all windows systems to the domain and at least one of your Linux systems.
     2. **Test:** I will log in as a domain user in each of the systems, and execute the `whoami` and `hostname` commands in the command line. 
     3. **Expected Results:** Each system will show the domain username and the system the user is logged onto.
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
6. First Lastname
     1. **Requirement/POC:** Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
7. First Lastname
     1. **Requirement/POC:** Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
8. First Lastname
     1. **Requirement/POC:** Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
9. First Lastname
     1. **Requirement/POC:** Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
10. First Lastname
     1. **Requirement/POC:** Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.
     2. **Test:** Detailed steps of how you will test this.
     3. **Expected Results:** What a passing test should look like
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
11. Hayley Froio
     1. **Requirement/POC:** Use Ansible to install an apt-package.
     2. **Test:**
     3. **Expected Results:**
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
12. Hayley Froio
     1. **Requirement/POC:** Use Ansible to install a yum package.
     2. **Test:**
     3. **Expected Results:**
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
13. Hayley Froio
     1. **Requirement/POC:** Use Ansible to add a new Linux local user can be an SSH user or one with a password.
     2. **Test:**
     3. **Expected Results:**
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
14. Hayley Froio
     1. **Requirement/POC:** Use Ansible to add a new Windows domain user.
     2. **Test:**
     3. **Expected Results:**
     4. **Actual Results:** What actually happened?
     5. **Pass/Fail:** Did Expected == Actual?
1. Hayley Froio<br/>Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.</td><td>I will log in to each of these systems when either DC1 is powered off as a domain user. In the command prompt, I will execute the commands `whoami`, `hostname`, and then ping the IP address of the powered off domain controller. </td><td>Each system will show the domain username, the system the user is logged onto, and the ping will fail.</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>2. First Lastname<br/>DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>3. Hayley Froio<br/>MGMT2 will be an Ansible controller system that can control your entire domain (including the firewall), with the exception of Windows workstations. You should be able to run interactive commands against all these systems.</td><td>Detailed steps of how you will test this. ansible windows -i inventory.txt -m win_ping --ask-pass ; ansible linux -m ping -i inventory.txt ; anible firewall -m ping -i inventory.txt</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>4. Hayley Froio<br/>Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>5. Hayley Froio<br/>MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all windows systems to the domain and at least one of your Linux systems.</td><td>I will log in as a domain user in each of the systems, and execute the `whoami` and `hostname` commands in the command line.</td><td>Each system will show the domain username and the system the user is logged onto.</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>6. First Lastname<br/>Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>7. First Lastname<br/>Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>8. First Lastname<br/>Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>9. First Lastname<br/>Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>10. First Lastname<br/>Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>11. Hayley Froio<br/>Use Ansible to install an apt-package.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>12. Hayley Froio<br/>Use Ansible to install a yum package.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>13. Hayley Froio<br/>Use Ansible to add a new Linux local user can be an SSH user or one with a password.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><td>14. Hayley Froio<br/>Use Ansible to add a new Windows domain user.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
</tbody>
</table>