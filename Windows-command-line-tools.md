* There are times in which the command line would be the only option or a more useful one. In order to enter the command prompt as an administrator, a right click instead of left click will provide the option. Here are some popular commands for windows:
> * Ctrl+Shift+Enter, runs a command as an administrator
> * Help command* or command* /?, provides a description of what the command does
> * Exit, closes the current command prompt
> * Cls, clears the screen
> * Shutdown /s /t nn, shutdown the computer after “nn” seconds. Alternatively, an “r” instead of S will restart the computer and a “/a” after shutdown will abort the command.
> * Dism, Manages Windows Imaging Formats
> * Sfc, scans and repairs system files
> * Chkdsk, checks disks for errors, fix them, and move data if bad sectors are encountered.
> * Diskpart, switches you to the disk partition
> * Tasklist, lists current running programs. Alternatively taskmgr.exe can be used.
> * Taskkill, kills a process (taskkill /IM 123.exe*) or (taskkill /pid 987* /t)
> * Gpupdate, forces a group policy update (/target:computer|user /force)
> * Gpresult, shows computer settings of the present computer or remote device (gpresult /r) (gpresult /user* sgc/domain* /v)
> * Format, formats a disk to be ready to use (format D*:)
> * Copy /v, copies files (copy /v 123.txt* E*:) we can add the “ /y” after /v to tell the system to respond yes to any prompt that may occur.
> * Xcopy, copies files and subdirectories (xcopy /s 123* E:\789*). Robocopy does the same but with extra features, including resume copying.
> * Regedit.exe, makes changes to registry values, can be used for selective backups.
> * Defrag, defragments a disk
> * Perfmon, views detailed performance information. 
> * Msconfig, Reconfigures the boot process for troubleshooting and diagnosing the boot process.
> * Msinfo32, Views hardware and configuration information for your computer.
> * Eventvwr.msc, logs component of the operating system (the central location for all logging activity)
> * Ipconfig /all: Displays TCP/IP settings such as, MAC address, DNS and lease information.  
> * Ipconfig /release: Release your IP address. Additionally, /renew, renews it.
> * Netstat: Displays TCP/IP protocol statistics and connection information (Tells you who is connected to your system,open ports, switch,process ID of the program that opened the port)
> * Nbtstat: Troubleshoots NetBIOS over TCP/IP (nbtstat -a IP*, vshows remote NetBIOS’ name.  
> * Nslookup: Troubleshoot DNS problems (List all records in DNS)
> * Arp: Troubleshoot ARP, (Arp -a shows ARP cache. 

* The server message protocol (SMB) is a way for computers to talk to each other.
* When a client requests something from the server, the response request protocol triggers, facilitating the sharing between network computers.
* Once the user accesses the remote server this person has access to it as if it was its own computer.
* SMB was originally designed at IBM in 1983, later Microsoft decided to merge it with their LAN manager and continue to add features to it.
* Microsoft's changes created some significant traffic in the network because this was designed for small LANs. As time passed, Microsoft kept improving it and refining it adding features like end-to-end encryption. Since then there have been multiple implementations on over ten different instances.
* SMB uses an open port (445) that is wormable which can and has been used in the past with malicious intent. This being said, an open port doesn’t really mean a dangerous port, under the right conditions the port can be safe.
* Some ways to secure these ports are:	
> * Avoid exposing the ports
> * Keep systems updated
> * Use a firewall or endpoint protection
> * Use a VPN
> * Isolate internal network traffic (VLANs)
> * Use MAC address filtering
> * Use a risk and attack surface management program.

* This is an important reading since it provides us with some windows commands that are important not just for the assignment but to know and utilize in the future. Additionally is talks about the risk and importance of the ports being used when collaborating with other servers.

Cited Source:
> Https://www.upguard.com/blog/smb-port

> https://gcit.enschool.org/ourpages/auto/2017/8/2/56105037/220%20901%20Cheat%20Sheet%202017.pdf
