* Network Are Translation(NAT) gives users the ability to translate one single public address into many private ones, it can also translate port numbers masking the one that the user is utilizing, so there are no problems if devices in the same network request the same IP and port.
* Normally NAT translates the incoming IP address from WAN into a private one to the LAN, and in the same way, packets coming from the LAN with a private IP get a public IP after they pass the router to the WAN.
* On the other hand, in the slightest case that the pool runs out of IPs, the data packets will be dropped and an unreachable ICMP will appear.
* There are basically 4 phases for the address in the NAT process.
> * Inside Local Address: This is the IP address that has been assigned to the host, only the inside network knows this info
> * Inside Global Address: IP that represents one or more inside local IPs to the outside, what the outside network sees
> * Outside Local Address: Actual destination IP after translation.
> * Outside Global Address: This is the destination  IP before translation, how the outside network sees the outside host.
* Also, there are 3 types of configurations for NAT
> * Static: This is a one to one mapping between a legally registered public IP and a single unregistered private IP. frequently used for web hosting and not by organizations, since it would be costly to use a one to one system. 
> * Dynamic: Similar to the first one but in this case, the public IP is selected from a pool , not mapped, also costly since there has to be enough public addresses. 
> * Port Address Translation: The most used type since one public IP translates into many local IPs, aka NAT overload. Additionally, ports are used to distinguish the traffic.
* Therefore, NAT can be very useful because it conserves legally registered IPs, provides privacy by hiding the user’s IP and eliminates address renumbering when a network evolves.
* On the other hand, IP translation provokes delays, restricts the use of some applications, complicates tunneling protocols and the router tamper with port numbers.
***
Definitely a great tool to enhance privacy and prevent public address exhaustion. 