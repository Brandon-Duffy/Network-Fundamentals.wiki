Static Routing on Edge Routers - I was unsure of what an Edge Router was, so i looked it up. It is different from Packet Tracer, obviously, and to enable static routing, it would look like this:

(CLI)
configure
set protocols static route 0.0.0.0/0 next-hop <gateway-address> description default
set protocols static route 0.0.0.0/0 next-hop <gateway-address> distance 1
commit ; save

You need the destination network, next hop address or interface, description, distance, and to "enable/disable"


*Troubleshooting steps* - I had many troubleshooting steps during this, mainly for some reason I was not able to get a successful ping from west to east. The connections worked from network to network on each side of their respective routers, but packets could not be sent from one network across a router to the next router, and so on. I felt like i was putting in the correct static routing commands in CLI, but turns out i was putting the incorrect subnet mask every time i entered it. 