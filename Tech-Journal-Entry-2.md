[[Home]]

#SNMP Setup

This first thing that had to be done was to setup Centos. For some reason the class had an issue with nmtui resulting in us acquiring an optional second centos box. I discovered if you go through and edit the file "ifcfg-ens192" in the network scripts directory using the instructions from last semester as a reference you can fairly quickly and easily get it up and connected. https://sites.google.com/a/champlain.edu/cncs-wiki/home/operating-systems/linux/network-configuration

The credentials for fw01's gui are admin/pfsense not the normal champ password that the list suggests: https://docs.google.com/document/d/1F5sJLewhPx8MtU7NSOhxK0Wu8tKrBlgIk0YnA2V6Sos/edit#heading=h.m87nwp9nkyur

How to disable root sshing: https://mediatemple.net/community/products/dv/204643810/how-do-i-disable-ssh-login-for-the-root-user

#TIP KEEP TRACK OF I'S L'S AND 1'S THEY ALL LOOK THE SAME!

Installing snmp on web01 and nmon is fairly straightforward:
on nmon its sudo yum install net-snmp-utils
on web01 its sudo yum install net-snmp-utils net-snmp (so just adding an additional item)\

However on web01 you will configure it further by copying it and creating a new version that simply removes most of the original config and replaces it with
com2sec myNetwork 10.0.5.0/24 SYS265
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none

following this you will enable and start it using systemctl and then adding port 161/udp to the firewall with
firewall-cmd --zone-public --add-port=161/udp --permanent
firewall-cmd --reload

installing snmp on ad01 is as simple as going to it in mgmt and using the add utilities function to install it, however you'll have ot change the firewall rules by enabling the "REmote Event Log Management" firewall group