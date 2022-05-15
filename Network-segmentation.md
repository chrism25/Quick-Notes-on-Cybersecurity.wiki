* Network segmentation is probably one of the best tools when it comes to protecting one’s data since the threat actors have to go through many paths before reaching it. Since the network can be segmented by bridges, switches and routers, the data is limited to only those who are intended for.
* Firewalls are great tools that protect us but in the case an actor gets to breach it and our data is segmented, the actor will have to keep working in order to get access to the other segmentations, many can get demotivated by realizing that there are more obstacles in the way.
* Most people can benefit from implementing network segmentation since it secures its data, only people totally relying on (SaaS) don’t have to worry about it. Even though it takes time, and implies cost, stopping actors from easily swiping all your data from a flat network pays when the time comes. Segmentation should be apply depending on network zones:
> * Users: This should be a zone by itself making sure of the given access control to users in active directory, and administrators’ control. 
> * Screened Subnet: Here is where the externally facing systems take place or like handshakin, public facing websites. 
> * Guest Network: This account if not in use should be disabled but if it is kept, it should have its own zone
> * IT Workstations: IT staff treats this zone as a dev for non-administrative work, and it should be separate for testing.
> * Servers by Department: Within this zone a public and a private drive should be created and the private be segmented, so malware doesn’t expand.
> * VoIP/Communications: As communication moves toward more APIs unique to your most used SaaS, it will become a more common attach surface. Additionally, segmenting it will boost its efficiency.
> * Traditional Physical Security: Physical breaches are more dangerous so cameras scanners and others in this field should have their own zone.
> * Industrial Control System: HVAC is a clear example that can be breached, therefore giving it its own zone and providing 2-factor authentication is important.
> * customer Databases: Because of all the compliance requirements and the sensitivity of the data, definitely its own zone. The level of segmentation and security should follow established guides.

* It is also important to configure the intrusion detection and instruction prevention system (IDS/IPS) to monitor all activity and logs should be revised.  
* Network segmentation provides damage control, improvement of access control, by reducing the attack plane it also reduces requirements if auditing, less network congestion means performance improvement, better analytics for the network and endpoint protection.

***

* A range of addresses or CIDR blocks can be represented by a CIDR notation, so the CIDR block is better utilized.
* Each IPv4 has 4 octets, which are 8-bit decimal numbers that add to 32 bits in a range from 0.0.0.0 to 255.255.255.255. CIDR uses “/” to represent how many bits make up the mask.
* A /16 indicates that half of the mask bits are being use and it will be in the range “****.****.255.255” the first octets on the right are always the firsts to be taken, adding to 16 bits so it doesn’t change. This CIDR block gives a range  of 65,536 IP addresses or 2^16
* increasing the /# by one, will cut the IP address in half 32,768(2^15), thus the larger the mask, the smaller the range.
