* In order to capture Network traffic one can use port mirroring(SPAN) or Terminal access point (TAP).
*  Port mirroring takes each incoming and/or outgoing packet from one or several ports/VLANs of a switch to forward them to another port where an analysis device is waiting. This is accomplished by assigning the source port from where the package will be copied and the destination ports so they can be analyzed there.
* The setup for the source ports can either capture all incoming and outgoing packets or only one of those, this setup will affect the performance of the analysis.
* Port mirroring tends to  be the most used solution because of its low cost, ability for remote setup, only option for capturing intra-switch traffic and capturing of traffic on several ports at once. However, it is important to take into account the CPU resources consumption, risk of missing packets because of congestion or utilization of full-duplex links, filters out physical errors, can alter the frame timing and has less priority than port to port data transfer so it may not be the best option for long term.
* On the other hand, TAP is a hardware device that is commonly used to monitor traffic between 2 points on a network connected by a cable.
* TAP consists of 3 ports A, B and a monitor port. The network cable between A and B is replaced by 2 allowing communication between the 2 points and copying all the packets to the monitor port.
* These are a good option because there are no dropped packets, includes hardware errors, provides full visibility, not detectable on the network, and can handle full-duplex as well as non-share networks.
* However, they are costly, there is no visibility on intra-switch traffic, may require 2 listening interfaces on the analysis device and are not appropriate for narrow traffic range.
***
Definitely some good knowledge for analyzing data, something that will be incredibly useful along the way.
