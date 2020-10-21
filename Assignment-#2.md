# How data travels through network (LAN, WAN, PAN, MAN and HAN)

## Abstract
This project serves to provide information on how data travels from one computer in the network to the other in the aspect of LAN, MAN, WAN, PAN and HAN networks.
## Introduction
**LAN** is a term probably familiar to everyone who has ever used a computer. It stands for Local Area Network and represents devices that are connected together in one place such as home, office, campus etc. But, as stated previously the main focus of this assignment is on the way in which data travels through a network.  
LAN can have two types which are Client/Server LAN and Peer-to-peer LAN. In the Client/Server type of LAN, devices are connected to one central server which manages all necessary functions, accesses, storage of the files and network traffic. Connections to the server are made wirelessly through Wi-Fi or with cables. Cabling used with LANs evolved with advancements in technology from coaxial cables in the earliest days to structured cabling which includes optical cabling, patch panels, twisted pairs and patch cables.  When it comes to peer-to-peer LAN, the central server does not exist but instead each device contributes to a successful network which is smaller than in Client/server LAN. The data is shared through wired system or wirelessly with the help of a switch or router.
<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%232/Documentation/LAN.png)
<br>
When a user wants to send data over the internet, TCP/IP (protocols that computers use to communicate with each other over the internet) breaks the information into packets, which are smaller parts/blocks of information that besides the data about information also contain some data that ensure that packets can travel safely through the internet until they reach their destination. There are also few pieces of hardware that are there to help this process such as routers, hubs, switches, bridges and repeaters. 
When it comes to LAN, we use hub or switch. Switch is more advanced than hub, because hub sends information to all devices in the network and device itself should choose whether he wants to accept the information, whereas switch can determine to which address information should be sent. 
When all requirements mentioned above are checked, we come to the most important part of the whole process of data traveling – OSI Model and its 7 layers. These layers are designed to ensure that data arrives to its destination intact. 
In application layer, users and quality of service are identified via attached header, and this layer is the only part of the process a user sees.  Next layer is presentation or sometimes called syntax layer which is concerned of encrypting the data and compression. Session layer establishes and manages the connections between applications. Transport layer as you can imagine is there to make sure the data is transported fully. Then we have network layer whose primary role is to find the best route for the message. Data-link layer controls the process and ensures that all packets are delivered and holds copies of them until it receives confirmation. Last layer is physical layer which encodes packets and sends them further to the medium which will carry them further.
There are of course some errors possible with LANs and they can come in form of bad setup of cables or some mechanical issue there, then it might happen that 2 computer have the same IP address in the LAN which will cause data transfer to fail. Another factor that can cause issues indirectly is certainly bad weather in form of floods, rains, storms etc. which further affect the LAN’s setup.
<br>
**WAN** stands for Wide Area Network, and its primary goal is to connect devices spread over the wide geographical areas into a network, or to connect different networks such as LANs into a single network, and all that by using different media such as telephone lines, cables and radio waves.  Some WANs are specifically built for a single organization and are often private, but there are also WANs build by ISPs that provide LANs with access to internet. There are different technologies that are used to establish successful WAN. Most often type way in which WAN is built is using ‘leased lines’. It is very expensive way where we have communicating circuit between multiple locations as stated in the contract. There is a router which connects LANs at both ends, and the established circuit line is always active.
Similar to with LANs,  ‘packet switching’ is also another way of setting up WANs. Another way is ‘cable modem’ which is very common all over the world. It is a type of network-bridge that uses radio waves and coaxial cable setup. Cable modems provide its users broadband internet access. 
Fiber optic communication sends pulses of infrared light through optical fiber. Light is the carrier of information, and this technology is used instead of ‘cable modems’ when there is a need of more security and less interference, but is also more expensive. 
Dial-up and Digital subscriber line can also be used to establish WAN.
<br>
**MAN**
Metropolitan Area Network is a network that connects multiple LANs and therefore covers larger area than LAN, but still significantly smaller than WAN. Still, it is very much in use today since it can connect cities or multiple branches of a firm into a private MAN. Setups for MAN are provided by network operators and are somewhat similar to those mentioned in WAN settings. We have leased lines, and high performance routers, fiber based connections that are in use in order to provide faster data transfer in the network. Wireless LANs exist, so it is only logical that there are Wireless MANs (WLAN) as well and they work similarly to WLANs where users connect to hotspots which are available on several locations in MAN, but only in those locations where cabling has been laid.
<br>
**PAN**
Personal are network has the range of only few meters and is used for connecting modern devices such as smartphones, PSs, laptops, TVs in order to enable data transmission between them. Data is transferred via USB or FireWire. Wireless PAN is also very popular since, the users don’t want unnecessary cables in small spaces and this is possible with the use of Bluetooth, Wireless USB, ZigBee…
PANs are most often used to connect devices used for entertainment such as headphones, gaming consoles etc, but they can be connected to other, larger networks as well. That process is called uplink.
<br>
**HAN**
Home area network is the network which has a goal to enhance quality of life. It is different to PAN because it has bigger range and connects smart devices such as printers, computers, smart meters, smart plugs, heaters, air conditioners and so on. It provides user with the ability to control and monitor these devices in order to reduce energy consumption as well as to provide more security to the home.
It uses similar setup to the one of LAN, with modems, routers, network bridges and wireless access points. Wireless setups are more common since they are very easy to install and do not have many cables which would decrease home décor.
HAN can be centralized or decentralized. If it is centralized, all devices are connected to one controller which sends and receives data wirelessly, to and from other devices in the secured network. Problem is if the controller fails, the whole system fails. Centralized system is easy to implement since only controller needs to be programmed. If the system uses wired communication, controller can be connected to battery, so in case controller fails to operate, not all functions are lost since the sensors are powered through wires. In the decentralized systems, there are multiple sensors connected to multiple controllers, but this technology is very robust and not so easy to install. 


## Methodology

![4 way handshake](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%231/Documentation/4%20way%20handshake.gif)

"KRACK" stands for Key Reinstallation Attack and their purpose is stealing credentials, credit card numbers, or any other type of data transmitted over the network which can be used against the victim.

As stated previously, every encrypted WPA2 connection begins with a four-way handshake sequence. Trick is that not the entire sequence is required for reconnecting. In order to establish faster reconnections, only the third part of the "four-way handshake" needs to be retransmitted. This means that, once a user reconnects to a familiar Wi-Fi network, that network resends them only the third part of the handshake sequence. Process of resending can occur multiple times to make sure the connection is successful. That repeatable 3rd step is the vulnerability that can be exploited.
Further process is explained below:
"An attacker can set up a clone of a Wi-Fi network that the victim has previously connected to. The clone network can provide access to the Internet, so the victim won’t notice a difference. When the victim tries to reconnect to the network, the attacker can force them to join the clone network instead, positioning themselves as a on-path attacker. During the connection process, the attacker can keep resending the third part of the handshake to the victim’s device. Each time the user accepts the connection request, a small piece of data is decrypted. The attacker can aggregate this series of communications to crack the encryption key. Once the WPA2 encryption has been compromised, the attacker can use software to capture all the data transmitted by the victim over the Wi-Fi network."

![before after krack](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%231/Documentation/before%20after%20krack.jpeg)

## Results
According to the research, developers and security experts discovered these vulnerabilities before the hackers, and that is the main reason there are not many reports of KRACK attacks today. However, by reversing the process and understanding how KRACK attacks actually work, developers came through with possible solutions for this problem. 
First and most important a user can do is to always keep their devices updated, simply because operating systems are always patching these vulnerabilities to make sure that they are not used against their clients.
Second thing is to be remembered when surfing the web. Users should use "HTTPS" secure connection when browsing whenever possible, since this option is available in most of the browsers.
Third thing a user can do to increase security is SSL. "SSL (Secure Socket Layer) is the standard security technology for establishing an encrypted link between a web server and a browser. This secure link ensures that all data transferred remains private. It’s also called TLS (Transport Layer Security)." 
There are millions of websites who have already implemented SSL in order to protect the data of their customers.
## Conclusion
Internet is everywhere and it is a very significant part of our everyday lives. While we continue to use its advantages to our own benefit, we must not forget that nothing is perfect and there is always the other side of the coin. The same thing applies to Wi-Fi. KRACK attacks are just one downside of Internet. So, in order to keep our data safe and secure, we should always keep our eyes open and our systems updated.
## Future work
There are lot of improvements possible in this field, and some of the ideas are to develop a software which would detect if a user is being attacked.
## References 
1. Abdullah Alabdulatif, Xiaoqi May, Lars Nolle, “Analyzing
and attacking the 4-way handshake of IEEE 802.11i
standard”, 8th International Conference for Internet
Technology and Secured Transactions (ICITST-2013):
382 – 387, 2013.
2. Aldo Cassola and William Robertson, “A Practical,
Targeted, and Stealthy Attack Against WPA Enterprise
Authentication”, Northeastern University College of
Computer and Information Science. 
3. “Key Reinstallation Attacks.” KRACK Attacks: Breaking WPA2, www.krackattacks.com/?fbclid=IwAR1C2EmQztflbXh2uTxkY2SYs_aipLRfw70BqdkKiMLoBhBAP0wnVG4-a_c. 
4. “What Is a KRACK Attack? | How to Protect Against KRACK Attacks.” Cloudflare, What is a KRACK Attack? | How to Protect Against KRACK Attacks. 

 