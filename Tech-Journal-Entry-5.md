Ansible

The first step I took before even looking at the lab and after assigning each machine to the correct network was to create a user 'joseph' with root access to avoid entering the Ch@mpladsfoljia;sldrkj password.

I had no difficulty configuring network addresses and such in centOS

I had to refer to this tutorial: https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-10-cosmic-cuttlefish-linux
to set up networking in Ubuntu specifically by going to /etc/netplan and editing 50-cloud-init.yaml by replacing the original information there with:

`network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
     dhcp4: no
     addresses: [192.168.1.233/24]
     gateway4: 192.168.1.1
     nameservers:
       addresses: [8.8.8.8,8.8.4.4]
`

make sure to follow correct indentations, click edit to see how it's supposed to be formatted. I've decided github is poopoo with text editing.

https://www.itzgeek.com/how-tos/linux/ubuntu-how-tos/netplan-how-to-configure-static-ip-address-in-ubuntu-18-04-using-netplan.html

after that I ran into a dns resolution error which required me to follow the above tutorial to add `search: [joseph.local]` inbetween 'nameservers:' and 'addresses'

useradd: cent0s
adduser: ubuntu

https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-1604
this is the tutorial I used to copy rsa keys across the machines.