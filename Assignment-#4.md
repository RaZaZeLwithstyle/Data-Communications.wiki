# Differences between VPN, NAT and DHCP
## Abstract
This assignment will provide basic information on what are VPN, NAT and DHCP. After presenting that information, the focus of this assignment will shift to describe differences between them.
## Introduction
**VPN** stands for **Virtual Private Network** and the main purpose of this network is to give users higher level of online privacy. It accomplishes that by creating a private network, but is uses existing public networks to do so. It basically masks user's IP address and therefore making others unable to track his actions. Different layers of security (encryption) within VPN, serve to protect user's activity online (surfing, browsing is anonymous) and important data (ex. paying bills etc.)<br>![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%234/Documentation/vpn.png)<br>
**Network address translation** - **NAT** can be defined as a process in which a network device gives/assigns one network address to a computer, or a group of computers inside private network. Its main purpose is lowering the number of public network addresses a certain business or organization must use and by doing so it saves that organization's resources and increases its security. Over the time, NAT has become very popular because it has ability to conserve the global address space when the whole world was facing the limits of IPv4 address. With NAT one address can cover up all devices in a private network. It is very important aspect of network's firewall security since it provides more control of data traffic on both sides of firewall.<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%234/Documentation/NAT.png)<br>
**DHCP** or **Dynamin Host Configuration Protocol** is a network management protocol used on IP networks. Its main purpose is to automatically assign an IP address to every host on the network so that they can establish communication in that particular network. In today's world, speed is everything and even though DHCP was discovered few decades ago, it still plays a significant role in today's world as well and it still hasn't met its match when it comes to ensuring that devices are joined and configured correctly on the network. DHCP reduces time and errors because process is automatic, instead of assigning the addresses manually and it can also limit for how long one device keep its assigned address in the network. <br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%234/Documentation/DHCP1.jpg)<br>
DHCP has a couple of components.<br>
DHCP server is a device running DHCP service and it holds IP address and other related information. 
<br>
DHCP client is an endpoint device which receives information from a server (computer, phone, tablet..)
<br>
IP address pool - range of IP addresses available to clients.
<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%234/Documentation/dhcp%20pool.jpg)
<br>
Subnet - Subnet is a part/segment of a network. Networks are split into subnets in order to be easily manageable. 
<br>
Lease - Time length of the IP address held by a client. After it expires, client must renew it.


## Methodology
As stated in the introduction, the focus of this assignment is to describe the differences between VPN, NAT, and DHCP; but the truth is, they really do not have much in common except that they are all related to IP addresses. There really are no categories in which we can measure/evaluate the differences properly except maybe the range where VPN network communication is dominant.
<br>
Out of these three, it can be stated that DHCP has the most security issues. DHCP requires no authentication and therefore any client is able to join the network fairly quick and easy. That opens up numerous security risks from both client and server side, with misuse of information by unauthorized clients/servers. That is why DHCP are prone to DoS and Man-in-the-Middle cyber attacks.<br>
On the other hand, VPN's main use it to provide more safety and privacy on the network.
<br>
Differences between NAT and DHCP are very obvious once one understands their primary purposes. In simple words, DHCP is used for helping new clients on the network, by assigning an IP address dynamically, whereas, NAT is for translating clients who are already on the network to different IP addresses also dynamically. After applying this, they appear to the other networks like they have a different IP address than they actually do.
<br>
VPN and NAT can work together if configured properly, but they also can create issues, since the NAT changed one part of IP address of the data packages, which can cause that package to not be recognize further in VPN. In simpler words, after a packet goes through the NAT process, it has a different network address, but after a packet goes through the VPN tunneling process, it has the same network address. That is where errors can occur. 

## Results
In methodology, security risk for DHCP is explained and although it is not very reliable, the DHCP does address some of these issues with **Relay Agent Information Option**. This option 'tags' messages as they appear on network and allows admins to have at least some control of the data in the network by tracking those tags and making sure they are not misused.
<br>
Other differences are also addressed and explained in methodology, but most important thing in understanding the differences is first understanding how each of them works and how each of them is related to the topic of IP addresses.
## Conclusion
The purpose of this assignment was to explain differences between VPN, NAT and DHCP. After presenting and explaining how each of them work, it can be concluded that finding the actual differences to compare one to another is hard. It is clear that each topic is related to IP addresses, but in different ways. Despite of that, some comparisons have been made and presented in the methodology.
## Future work
Future work can focus on more in-depth research of relationship between VPN and NAT, as well as finding new ways of making DHCP more secure.
## References 
1. https://us.norton.com/internetsecurity-privacy-what-is-a-vpn.html
2. https://whatismyipaddress.com/nat
3. https://www.networkworld.com/article/3299438/dhcp-defined-and-how-it-works.html
4. https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_73/rzaja/rzajavpnnat.htm

 