[[Home]]

#SNMP Setup

This first thing that had to be done was to setup Centos. For some reason the class had an issue with nmtui resulting in us acquiring an optional second centos box. I discovered if you go through and edit the file "ifcfg-ens192" in the network scripts directory using the instructions from last semester as a reference you can fairly quickly and easily get it up and connected. https://sites.google.com/a/champlain.edu/cncs-wiki/home/operating-systems/linux/network-configuration

The credentials for fw01's gui are admin/pfsense not the normal champ password that the list suggests: https://docs.google.com/document/d/1F5sJLewhPx8MtU7NSOhxK0Wu8tKrBlgIk0YnA2V6Sos/edit#heading=h.m87nwp9nkyur

How to disable root sshing: https://mediatemple.net/community/products/dv/204643810/how-do-i-disable-ssh-login-for-the-root-user