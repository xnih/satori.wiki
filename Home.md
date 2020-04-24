# FAQ
## What is the difference between satori and nmap using the -O or -A options?
nmap is an active scanner, it has to send packets out to determine the OS. For it to be able to determine the OS, the system has to respond to those packets. If the local FW is enabled on the device nmap is scanning, it will fail to be able to detect the OS running on the device. 

Satori on the other hand is a passive program, it utilizes the packets it sees the system sending out already to determine the OS. Both programs have their specific uses and short comings. Satori ultimately needs to be able to see traffic from a system you're trying to fingerprint or determine the OS on. In some cases, such as SMB or DHCP, it just needs to be on the same segment and then it will see the broadcast packets that the system sends out. In other cases, such as TCP or HTTP it needs to be able to see the traffic that isn't designated to the system running satori, so you'll need to have a span or tap setup and feed that network traffic to satori.

## What other passive OS Fingerprinting tools are out there?

p0f is probably one of the other main passive fingerprinting tools out there.  They are now up to version 3 of that product.  I have the general code in place for satori to utilize their older fingerprint files from v1 and v2 I believe, but I have not looked at their v3 format at all.  The code to utilize their older fingerprint files has not been completed in the python rewrite just yet.  I believe it is probably 95% or more done, but as those fingerprints are so old anymore it has not been worth my time just yet to complete and troubleshoot the code.  Older versions just fingerprinted the tcp stack though, it did not utilize http user agent or server strings, nor did it do smb or dhcp fingerprinting.

prads is another one that has been utilized by a number of different tools over the years.  It does both tcp os fingerprinting and service fingerprinting.

### Is there a plan to add p0f v3 fingerprint capability into Satori?

At this time no, but if there is enough interest in it, I may add it in the future.  I've also been a fan of p0f, but not knowing when I'll have free time I can't commit to adding it.

## How to I edit the config files

A buddy wrote a program years ago and has kept it fairly up to date over the years.  If you are on windows and don't want to just edit it with notepad++ or something else you can check out his program here:
https://cycocrew.pagesperso-orange.fr/delphi/applications.html

As of this writing it is:  Fingerprint Editor 1.00.15 (2019.09.22)

### That program still points at our old chatteronthewire.org site so this doesn't work, how to I fix that?

Modify the FingerprintEditor.def file and change it to to the following to grab the latest files from the github repo:
SMB Browser Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/browser.xml|browser.xml
DHCP Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/dhcp.xml|dhcp.xml
DHCPv6 Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/dhcpv6.xml|dhcpv6.xml
ICMP Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/icmp.xml|icmp.xml
MAC Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/mac.xml|mac.xml
SIP Server Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/sip.xml|sip.xml
SMB Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/smb.xml|smb.xml
TCP Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/tcp.xml|tcp.xml
Web Server Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/web.xml|web.xml
Web User Agent Fingerprints (Satori)	https://raw.githubusercontent.com/xnih/satori/master/fingerprints/webuseragent.xml|webuseragent.xml
MAC Address Block Large (MA-L) (IEEE)	http://standards-oui.ieee.org/oui.txt|Vendors.def
DHCP Options (IANA)	http://www.iana.org/assignments/bootp-dhcp-parameters/bootp-dhcp-parameters.txt|DHCPOptions.def
DHCPv6 Options (IANA)	http://www.iana.org/assignments/dhcpv6-parameters/dhcpv6-parameters.txt|DHCPv6Options.def
ICMP Types (IANA)	http://www.iana.org/assignments/icmp-parameters/icmp-parameters.txt|ICMPTypes.def
Device Types (Devonic)	https://cycocrew.pagesperso-orange.fr/delphi/DeviceTypes.def|DeviceTypes.def
OS Classes (Devonic)	https://cycocrew.pagesperso-orange.fr/delphi/OSClasses.def|OSClasses.def