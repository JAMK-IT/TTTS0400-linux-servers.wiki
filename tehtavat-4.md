# 1.

[Network topology picture](https://www.dropbox.com/s/07m62ltxrwi615j/Screenshot%202016-02-04%2011.28.53.png?dl=0)

Make (or clone) a third virtual machine. Then make a network topology for your virtual machines as in the picture  in the link above. Make the network configurations in a config file so that the changes will stay.

(Remember to shutdown your vm and add more network interfaces from the virtualbox to the router machine. Also remember to reboot init.d/networking when making changes)

Enable the routing for the machine in the middle and test the network with ping command. Ping all the possible combinations. You can also try the option -R for the outermost machines.

Install Wireshark on the router machine and see possible error messages if the network is not working.

# 2. Routing table

How does the routing table look?

# 3. Iptools2

Search from man pages or from internet how can you make following configurations with iptools2? Check if your configurations work.

- Network interface UP or DOWN
- Showing the configuration of the interface
- Showing the routing table information
- Adding IP address to the interface IP-osoitteen lisääminen verkkorajapintaan
- Deleting an IP address from the interface
- Adding a gateway
- Deleting a route from the routing table

# 4. TCPDUMP

Install and open the tcpdump (instructions: man tcpdump) to listen one of the inner network interfaces. Then make the outermost machines to ping each other and check the output.

# 5. MTR

Get familiar with MTR tool. What can you do with it? See if it works.

# 6. Configuration of bound interfaces

Search for materials & internet for following:
- What is bound interfaces default value for parameter 'miimon'? 
- What does modes 1,3,5 and 6 do?