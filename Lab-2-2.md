Note: I am on campus, pinging my laptops Default Gateway results in 100% loss/failure.

A MAC address is basically a unique physical identifier of a piece of hardware given by the manufacturer. The MAC address enables data to go where it is supposed to go within a LAN. The addresses are in hexadecimal, the first 6 digits are the manufacturer, the last 6 are the serial number assigned by the manufacturer of the NIC. 

Retrieving a MAC address is easy. All you need to do is open the Command Prompt on your computer and input "ipconfig /all" and press enter. Lots of network information will pop up like IPv4 Address, adapters, etc. In Windows 10, the MAC address is called the Physical Address. An example would be A8-A1-58-85-A2-A1.

Wireshark is basically a network analyzer. You can see where you are sending and receiving information via packets, allowing you to click on a packet and see information on where it came from/where it was sent to. Network administrators can use the information Wireshark gives to determine whether or not there is any latency, packet loss, or see if anything is malicious in nature. 

Once you start capturing packets if you ping a website, you can stop it and a list of packets will show up. You can search for things in the search bar like TCP/ICMP, and packets with those protocols will pop up. 