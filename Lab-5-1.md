**How did you connect to a router?**  Basically, you need to ensure your computers Default gateways are the same first three sets of numbers. For example "192.168.10.x". Once you have set your default gateway on your computer, you need to go onto the router to have the same set of numbers for the IPv4 address. Go back to the PC and input an IP address that has the last number sequence different from the default gateway. 

For example: Default gateway of PC1 is 192.168.10.1. Put that gateway address into the router as the IP for the port its connected to, then go back to the PC and input 192.168.10.2 as its IP on its port. 


This lab was a challenge for me not having the instructions given on a platter, my main problem was the default gateway situation. I was getting to mixed up in making sure the first 255.255.255.x was correct for each PC which made it impossible for me to ping the "Hello" PC to "Ping Me!"