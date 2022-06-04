* Port scanner is a key computer program that checks network ports for open, closed or filtered statuses. It is also utilized by actors to find ways to infiltrate the network and see the services running on it.
* A port scanner sends a packet to a port to check the status, this request is to connect to a specific TCP or UDP port, actors can use it for infiltration but engineers use it to diagnose network issues.
*  TCP and UDP are the 2 kinds of network ports, each having 65,536 ports, is in these virtual locations that communication begins and finishes. Packets that travel the network have IP addresses that indicate the device and destination port; there are designated ports to services running on the device.
* The type of responses that port scanners can obtained indicate that the computer is ready to serve(Open, Accepted), that the port is unavailable because is in use(Closed, Not Listening) and that the computer ignores the requests(Filtered, Dropped, Blocked). Actors look for these open ports in order to exploit the device vulnerabilities. 
* Different circumstances require different techniques, among them Nmap provides 5 famous ones, which are:
> * Ping Scan: A ping that looks for any ICMP reply from any alive target. ICMP is commonly disabled externally and just open internally, although it is sometimes enabled to troubleshoot network issues.
> * TCP Half Open: Also called a SYN scan, fast and common scan that requests an ACK packet. Famous technique since the TCP 3 way is not completed making it hard to be detected. It can get SYN-ACK, RST and no response to determine the device’s port status.
> * TCP Connect: Same as the last scan but it completes the TCP connection which may trip alarms and logs in the system. Only plus side is the lack of privileges needed to be used.
> * UDP: Slower than a TCP scan but great for sending a specific payload to a target. The services available for these UDP ports are the advantage here.
> * Stealth Scanning: Actors primary choice since it performs a quiet and unobvious scan. This scan sends FIN packets which firewalls don’t really pay attention to. Additionally, Null packets can be used also not being log, but Microsoft OS will just show closed ports.
* Other scans are TCP ACK, TCP Window and -scanflags but these are not commonly used.
* In order to look for vulnerabilities and make sure open ports are being used correctly, one can use a dedicated port scan detector software application, intrusion detection systems(IDS) and Netcat utility program.
* However, some services or computers may fail from a port scan and running them without authorization may be considered an aggressive action.
***
Nmap is definitely a great tool to use so we can analyze a specific host and see the present vulnerabilities, not too hard to understand when working with Zenmap.
