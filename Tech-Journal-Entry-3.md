After installing setting up network configurations from the vcenter dashboard the first thing I did was update the ip address

This was done by altering /etc/netplan/01-netcfg.yaml following the instructions found at: https://www.liquidweb.com/kb/add-user-grant-root-privileges-ubuntu-18-04/ However I noticed that in my version I use "dhcp4: false" instead of "dhcp4: no" and the organization was a little different but I just set it up how I thought it should look and it worked fine.

I also added a new user named joseph, adding was the same as on centos but then to elevate this user's privileges I had to go to /etc/sudoers.tmp and add joseph under root with the same privileges. https://www.liquidweb.com/kb/add-user-grant-root-privileges-ubuntu-18-04/



