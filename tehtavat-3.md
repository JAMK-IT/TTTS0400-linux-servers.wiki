# Exercises - Third lesson

For these exercises we need to make a new virtual machine. Do as you did the first time: Debian with 1gb memory, don't install desktop etc...

Also go to virtual machine settings -> network and set the internal network for both of the machines!

## Exercise 1

Open your previous virtual machine and set a static ip for eth0
- ip: 192.168.0.5
- netmask 255.255.255.0

## Exercise 2

Open your second (the new one) virtual machine and set a static ip for eth0
- ip: 192.168.0.10
- netmask 255.255.255.0

## Exercise 3

Type 'ifconfig' for both. How does the information differ within these virtual machines?

## Exercise 4

Ping the other virtual machine with both of the machines to see if the connection works.

## Exercise 5

Try to ping with the packet interval being 0.1. Does it work? Try it with and without sudo.

## Exercise 6

For the second virtual machine, add two ip aliases and see if they work

## Exercise 7

Try the also ping with the route option

## Exercise 8

Try to ping with the flood option for few seconds. How many packets were sent?

## Exercise 9

Search from google how does ifconfigs ipv6 commands differ

## Exercise 10

Search for google what does the following terms mean:

- Stateless autoconfiguration
- Address types
 - Unicast
 - Multicast
 - Anycast 
