<table class="t1" summary="SYS265 Group 1.2 Final Project">
<caption>SYS265 Group 1.2 Final Project</caption>
<thead>
<tr><th>System</th><th>Decription</th><th>Notes</th></tr>
</thead>
<tbody>
<tr><th>[[FW1]]</th><td>PFSense Firewall between<br/>SYS265-WAN and GROUP1.2-LAN</td><td>- WAN on 10.0.17.12<br/>- LAN on 172.16.1.2</td></tr>
<tr><th>[[Docker]]</th><td>Ubuntu 18.10 Cloud Server</td><td>- LAN on 172.16.1.5<br/>- Docker<br/>- Dockerized CMS</td></tr>
<tr><th>[[DHCP1]]</th><td>Centos 7</td><td>- 172.16.1.10<br/>- Redundant DHCP<br/>- Controlled by Ansible via SSH/RSA Keys</td></tr>
<tr><th>[[DHCP2]]</th><td>Centos 7</td><td>- 172.16.1.11<br/>- Redundant DHCP<br/>- Controlled by Ansible via SSH/RSA Keys</td></tr>
<tr><th>[[DC1]]</th><td>Server 2019 Core</td><td>- Redundant ADDS and DNS Services<br/>- 172.16.1.12</td></tr>
<tr><th>[[DC2]]</th><td>Server 2019 Core</td><td>- Redundant ADDS and DNS Services<br/>- 172.16.1.13</td></tr>
<tr><th>[[MGMT1]]</th><td>Server 2019 GUI</td><td>- 172.16.1.14</td></tr>
<tr><th>[[W1]]</th><td>Windows 10</td><td>- DHCP Client/Domain Joined .100-.150</td></tr>
<tr><th>[[W2]]</th><td>Windows 10</td><td>- DHCP Client/Domain Joined .100-.150</td></tr>
<tr><th>[[MGMT2]]</th><td>Ubuntu 18 Cloud Server</td><td>- Ansible/Network Management<br/>- 172.16.1.16</td></tr>
<tr><th>[[DFS1]]</th><td>Server 2019 Core</td><td>- Distributed File System that Stores Domain User Profiles & Desktop<br/>- 172.16.1.17</td></tr>
<tr><th>[[DFS2]]</th><td>Server 2019 Core</td><td>- Distributed File System that Stores Domain User Profiles & Desktop<br/>- 172.16.1.18</td></tr>
<tr><th>[[Util]]</th><td>CentOS 7</td><td>- Domain Joined<br/>- 172.16.1.15</td></tr>
</tbody>
</table>

* [[Video demos links]]
* [[RVTM]]

make screenshots of all systems after milestone 1
edit finalized addresses for W1, W2, MGMT2, DFS1, and DFS2
use ncli instead of nmtui for centos and ubuntu
It is an excellent idea for the other team member to run the test to ensure the validity of the test procedure.