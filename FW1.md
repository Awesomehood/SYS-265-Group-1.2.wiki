# Initial System Configuration:

* Configuration on the FW1 Machine
     * Before opening the VM, in settings, change network adapter 1 to WAN and network adapter 2 to the LAN connection
     * Power on and open the VM
     * The WAN interface should be named em0 (or vmx0) and the LAN interface should be named em1 (or vmx1)
     * Edit the WAN interface with the following inputs:
          * 2
          * 1
          * n
          * 10.0.17.12
               * This is a unique address that you will be given
          * 24
          * 10.0.17.2
          * n
          * ENTER
          * n
     * Edit the LAN interface with the following inputs:
          * 2
          * 2
          * 172.16.1.2
          * 24
          * ENTER
          * ENTER
          * n
          * n
     * Test that the configuration is correct by pinging google.com in the command line (accessed through option 8)
* Configuration in the Web Browser
     * Perform the following steps on a system that has access to a web server and has a gateway and DNS server address of FW'1s LAN interface. In this case, we will be following these instructions on the Windows 10 system W1.
     * Navigate to https://172.16.1.2 and login using the username **admin** and the password **pfsense**
     * Follow the FW wizard and make the following changes:
          * hostname:fw1-final
          * domain: final.local
          * Primary DNS Server 8.8.8.8
          * Uncheck block RFC1918 Private Networks (Step 4)
          * Change the default password
     * The system you are on should be able to ping your LAN's default gateway 10.0.5.2 and resolve and ping google.com

***
