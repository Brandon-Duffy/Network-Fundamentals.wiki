Configuring static routes = 

To configure static routes, you need the network address, subnet mask, and which of its interfaces to send out of. For example:

R1(config) #ip route "192.168.30.0 255.255.255.0 10.10.20.2"" is what would be written in a routers CLI. the first address is the network address, the next is that networks subnet mask, and the last is the route in which information will be sent from. 

For multiple routers and connections, all must be routed this way. 