-Lab 01 - 09/04/22

In this lab we set up our virtual environment and configured the network so that our virtual machines could be accessed remotely.

We worked on vcenter to modify our VMs settings which was really neat to me. We added network adapters and we set up LANs and WANs. Assigned the correct IPs and default gateways.

To get to virtual environment,
1. go to viewportal
2. go to html
3. vdmi
4. chrome -> vcenter

-Lab 02 - 9/12/22

In this lab we set up active directory and configured the DNS and default gateways which allows for interconnectivity between the virtual environments, we also assigned an admin user. We also added wks01 to the domain so it was on the network. We also changed the name of the computer so that we could identify our system and got rid of the random name windows gave.

-Lab 03 - 9/20/22

In this lab we configured our dchp01 VM's on vcenter and added them to the domain controller so they were all linked into the same network. We first had to set the static IP on dhcp01 by using the 'nmtui' command and then we had to configure it on the wks01. We then pinged the dhcp01 vm from the wks01 just to make sure it was online. I then tried to set up SSH but after hours of getting port 22 errors, I had to just finish the lab and try and work around it.

-Lab 04 - 9/26/22

In this lab we configured our dhcp servers on vcenter so that we could assign a dynamic IP to our vms, we started by starting an ssh session from ad01 to dhcp01 we then configured the text file using the command "vi /etc/dhcp/dchpd.conf" and shift+i puts you in insert, shift+q exits you from typing mode, and :wq is what you type after shift+: to exit the text editor, if we didnt change that text file, the dhcp system wouldnt know the information it needs to function properly. Then we started the dhcp services by using "systemctl start dhcpd" and "systemctl status dhcpd" to check if it was online. Then finally on wks01, we had to go to IPv4 settings and change the IP assignment to dynamic instead of static.

-Securing SSH - 9/27/22
 I changed the "PermitRootLogin" line from yes to no to disabled root log in and restarted the file. I retried the process and commented out the line and all of that but still no luck so then I tried another method and I did echo "DenyUsers root" > /etc/ssh/sshd_config and I can no longer ssh in as root so all worked out in the end as it blocks the ability to log in to SSH as the root user.

-File Perms - 9/27/22
I had some troubles with this lab but I got the basics of it down. First you have to make new users, then make a group, set the user in that group, and make directories, or there's no where for files to go. 
To change what groups can access a file do "chgrp {group name} /directory name/filename"
To change who owns a group do "chgrp {group name} /{directory name}"
To change a users group to "chgrp {user} {group}"
To change specific access for a group do "chmod g+wrx (write, read, execute) /group

-Lab 5 - 10/2/22
In this lab we set up group policies using server manager on our ad01 machines, we made organizational units and made groups and new users and set policies for these users.

Exam Prep
For the first step in my exam, it will be setting up the firewall, which starts by powering on and then setting the LAN and WAN, then assigning the correct interfaces in the console, then assign the IPs (10.0.5.X), then assign the LAN to the wks01 machine and configure pfsense after assigning a static IP of 10.0.5.X, after I change the name of the machine of course. PFsense is the firewall so the login is fw01-burke, domain is burke.local, and 8.8.8.8 for dns, and remember to check RFC1918 networks for "Block private networks from entering via WAN" then check the connectivity and it should be all up and running, then you can do dhcp.

-Lab 8 - 10/25/22
In this lab we set up our FS servers, I did this server from my room using a view portal session and then I rdp'd into Joyce and did it like that so it was a little bit slower but it works. I started by configuring my File server which already had network connectivity via DHCP so I only had to change the domain and then I set up the services and features on Server Manager on AD so I can manage the files via AD, I then installed a GPO for a group OU so that the S drive was visible, you do that by linking a GPO and then going to settings then User Configuration -> Preferences -> Windows Settings -> Drive Mappings and creating the new drive.

-DHCP is Down - 10/26/22
In this assignment, the DHCP servers were stolen so we had to configure a DHCP server on our windows server so that we could just have DHCP services assigned via the FS box, so we had to install the DHCP Server role on the FS on server manager then DHCP tools on the ad so we could actually access the GUI we then inputted the valid range of IPs we could assign, then we assigned the default gateway in the wizard, then the DNS servers and the domain name and resolve to make sure they can communicate once we do that, go to the IPv4 settings on whatever machine is getting DHCP and swap from static IP to DHCP if needed.

-Web Server - 11/1
In this lab we set up and configured our web02 VM so that we could have a web server and logs assosciated with them. First we started by installing httpd by running sudo yum install httpd then adding the ports and services to the firewall, then changing the config files so we could have text and not the default apache page, next we installed php and made a second page that had a script we made counting down from 10, we then joined it to the domain after we installed realmd so active directory would be updated by running the commands "sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd" and "realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local" and then "realm list" and you have successfully set up a web server for your domain.

-Linux assessment 11/15
First, do yum -y install http://rpms.remirepo.net/enterprise/remi-release-7.rpm then do yum install epel-release

Next do yum-config-manager --disable remi-php54
then yum-config-manager --enable remi-php73

Third do, # yum -y install httpd
# yum -y install mariadb-server mariadb-client
# yum install php php-mysql php-pdo php-gd php-mbstring php-xml php-intl texlive

Then do, # systemctl start httpd
# systemctl enable httpd
# systemctl start mariadb
# systemctl enable mariadb

Then, # mysql_secure_installation and # systemctl restart httpd

Then do, # tar xf  mediawiki*.tar.gz 
# mv mediawiki-1.32.0/* /var/www/html/

Then, # mysql -u root -p 

Then on the MySQL do 
# CREATE DATABASE media_wiki;
# CREATE USER 'media_wiki'@'localhost' identified by 'mysecurepassword';
# GRANT ALL PRIVILEGES on media_wiki.* to 'media_wiki’@'localhost';
# quit;

Then follow the gui, 

Then do # scp /path-to/LocalSettings.php remote-server:/var/www/html/ 

and everything should be installed
