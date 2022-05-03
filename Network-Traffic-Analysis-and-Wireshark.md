* The network is in the 3rd layer of the OSI model, in charge of packet forwarding. This layer depends on a good flow of data from layer 2 which is composed by the MAC and data Link sublayers.
* At layer 2 switches learn the MAC address connected to the port switches to optimize the flow of traffic, this MAC address consists of the first 6 numbers that identify the NIC manufacturer and the last 6 are assigned by the card manufacturer. Additionally, layer 2 establishes protocols related to the structure of data frames placed on the network for data transmission.
* The Data Link sublayer was borne out of necessity, since network traffic, congestion and latency grew as time passed.
* Layer 3 provides the structure to efficiently transfer data from one network to another, providing an envelope over layer 2 that contains the receiver and sender. These addresses contain a specific network address and specific host that are directed to the network's router to be delivered. These addresses are also allocated in the IP and by reading IP one can tell if the communication is in the same network, layer 2, or different networks, routers.

* Wireshark is one of the few really good tools that captures network packets and breaks them down for analysis. It lets you analyze and secure the network in real time or offline. 
* A unit of data is known as a packet, Wireshark sniffs them and lets the user capture, filter and visualize them.
* Normally Wireshark is mostly used to trace connections to analyze network transactions and identify bursts of network traffic. 
* This is also a great tool to understand network traffic analysis, since it grabs entire streams of traffic one can see how communication takes place when protocols are involved and what happens when issues arise.
* However it doesn’t matter how efficiently this program analyzes live data if the user doesn’t understand how the network performs. One needs to understand all the protocols involved between your local computer and the remote system that it is communicating with, not other systems.
* In Addition, this program can filter and obtain just the information needed, but it won’t let you read data encrypted as it would normally let you read entire conversations. One would probably just be able to see the version of the TLS being used. Not to mention that it won’t be able to tell if the IPv4 is being spoofed or not.
*  Wireshark uses a color coding system to be interpreted like black being an issue. A clear example will be congestion produced by many retransmissions, these transmissions can be analyzed and reconfigure the router or switch to resolve the problem.  
***
Wireshark is a powerful tool that will help me understand and analyze network trafficking better, definitely a great addition to my database.

