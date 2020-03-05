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

later on the next issue that was run into was that towards the end even after installing Prometheus with ansible myself as well as three other people in the room who were working on the same problem had run into an issue where even though the promethues was installed and running correctly according to systemctl and on the correct machines but despite that we couldn't interact with it or display the web gui at all. We spent over two hours trying to fix this one problem and it ended up just being that we had all forgotten to let it through the centOS firewall. So I guess a useful tip would be to always double check the firewall and make sure you're not forgetting to do simply dumb shit before you start addressing more complex issues as this will only make that problem worse.