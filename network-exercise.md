# Network Exercise

![](http://i.imgur.com/o8wzcxZ.jpg)

## Instructions

Let's do this together.  

You can find clean installation of Debian, with sudo installed from: \\ghost\TmpNelipa  
Take it, and clone it 3 times. **Remember to initialize MAC-address**  
Name those clones VM1, VM2 and VMR.

## Useful commands & locations

- ifconfig
- ifup / ifdown
- ping
- route -n
- /etc/init.d/networking restart
- /etc/network/interfaces
- sysctl -p /etc/sysctl.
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