<table class="t1" summary="Requirements Verification Traceability Matrix">
<caption>SYS265 Group 1.2 Final Project</caption>
<thead>
<tr><th>Requirement/POC</th><th>Test</th><th>Expected Results</th><th>Actual Results</th><th>Pass/Fail</th></tr>
</thead>
<tbody>
<tr><td>1. First Lastname<br/>Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like, & can include command output/screenshot</td><td>What actually happened? If it worked, Expected should be Actual.  If not, make sure to document and tag as a Fail</td><td>Did Expected == Actual?</td></tr>
<tr><td>1. First Lastname<br/>Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.</td><td>Detailed steps of how you will test this.</td><td>What a passing test should look like</td><td>What actually happened?</td><td>Did Expected == Actual?</td></tr>
<tr><th>[[DHCP1]]</th><td>Centos 7</td><td>- 172.16.1.10<br/>- Redundant DHCP<br/>- Controlled by Ansible via SSH/RSA Keys</td></tr>
<tr><th>[[DHCP2]]</th><td>Centos 7</td><td>- 172.16.1.11<br/>- Redundant DHCP<br/>- Controlled by Ansible via SSH/RSA Keys</td></tr>
<tr><th>[[DC1]]</th><td>Server 2019 Core</td><td>- Redundant ADDS and DNS Services<br/>- 172.16.1.12</td></tr>
<tr><th>[[DC2]]</th><td>Server 2019 Core</td><td>- Redundant ADDS and DNS Services<br/>- 172.16.1.13</td></tr>
<tr><th>[[MGMT1]]</th><td>Server 2019 GUI</td><td>- 172.16.1.14</td></tr>
<tr><th>[[W1]]</th><td>Windows 10</td><td>- DHCP Client/Domain Joined .100-.150</td></tr>
<tr><th>[[W2]]</th><td>Windows 10</td><td>- DHCP Client/Domain Joined .100-.150</td></tr>
<tr><th>[[MGMT2]]</th><td>Ubuntu 18 Cloud Server</td><td>- Ansible/Network Management<br/>- Pick a free IP outside of the DHCP range</td></tr>
<tr><th>[[DFS1]]</th><td>Server 2019 Core</td><td>- Distributed File System that Stores Domain User Profiles & Desktop</td></tr>
<tr><th>[[DFS2]]</th><td>Server 2019 Core</td><td>- Distributed File System that Stores Domain User Profiles & Desktop</td></tr>
<tr><th>[[Util]]</th><td>CentOS 7</td><td>- Domain Joined<br/>- 172.16.1.15</td></tr>
</tbody>
</table>