# Network Exercise

![](http://i.imgur.com/o8wzcxZ.jpg)

## Instructions

Let's do this together.  

You can find clean installation of Debian, with sudo installed from: \\\ghost\TEMP\TempNelipa (user+pw: user/user)  
Take it, and clone it 3 times. **Remember to initialize MAC-address**  
Name those clones VM1, VM2 and VMR.

We're going to remake the network topology as in the image above. We se the gateways for vm1 and vm2 and enable packet forwardign on vmr so it works as a router. Then we should test if we can ping from vm1 and vm2 to outside world. What happens? In the end we're going to configure NAT. [See the slides here](https://www.dropbox.com/s/uy7x22k74tydxhw/NAT.pdf?dl=0)

## Useful commands & locations

- ifconfig
- ifup / ifdown
- ping
- route -n
- /etc/init.d/networking restart
- /etc/network/interfaces
- nano /etc/sysctl.conf
- sysctl -p /etc/sysctl.conf
- sysctl net.ipv4.ip_forward

## Interafes

### VMR

**Eth0:** DHCP (broadcast from virtualbox)

**Eth1:** (internal from virtualbox)

address: 10.0.0.1  
inet: 10.0.0.1  
netmask: 255.255.255.0  

**Eth2:** (internal from virtualbox)

address: 10.0.1.1  
inet: 10.0.1.1  
netmask 255.255.255.0  

### VM1

**Eth0:** (internal from virtualbox)

address: 10.0.0.2  
inet: 10.0.0.2  
netmask 255.255.255.0  
gateway: 10.0.0.1  

### VM2

**Eth0:** (internal from virtualbox)

address: 10.0.1.2  
inet: 10.0.1.2  
netmask 255.255.255.0  
gateway: 10.0.1.1  