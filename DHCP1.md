put network on lan
* Network Configuration (Static)
login as root
nmtui

    Select
    Select show for IPv4 Configuration
    IP address of 10.0.5.123/24
    Gateway of 10.0.5.2
    DNS of 10.0.5.5
    select automatically connect with space bar
    Add your domain to the search suffix in your network settings (search domains --> hayley.local)
    Hostname should be test-hayley
Adding a Privileged User *As the root user, enter "useradd (username)"

    Follow by entering "passwd (username)"
    A new password will be requested; enter it and then re-enter
    To give admin privileges, enter "usermod -aG wheel (username)"

systemctl restart NetworkManager

Login to test-hayley through PuTTy on mgmt01 with a normal account and enable root privileges
Open the main SSH configuration file for editing by entering vi /etc/ssh/sshd_config
Find the line #PermitRootLogin yes and edit it so that there is no # (which made it a comment) and yes is replaced no; save and exit the document
Restart the SSH by entering systemctl restart sshd