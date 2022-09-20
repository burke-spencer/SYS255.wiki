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