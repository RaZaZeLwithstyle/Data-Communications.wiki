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
<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%232/Documentation/osi.jpg)
<br>
In application layer, users and quality of service are identified via attached header, and this layer is the only part of the process a user sees.  Next layer is presentation or sometimes called syntax layer which is concerned of encrypting the data and compression. Session layer establishes and manages the connections between applications. Transport layer as you can imagine is there to make sure the data is transported fully. Then we have network layer whose primary role is to find the best route for the message. Data-link layer controls the process and ensures that all packets are delivered and holds copies of them until it receives confirmation. Last layer is physical layer which encodes packets and sends them further to the medium which will carry them further.
There are of course some errors possible with LANs and they can come in form of bad setup of cables or some mechanical issue there, then it might happen that 2 computer have the same IP address in the LAN which will cause data transfer to fail. Another factor that can cause issues indirectly is certainly bad weather in form of floods, rains, storms etc. which further affect the LAN’s setup.
<br>
**WAN** stands for Wide Area Network, and its primary goal is to connect devices spread over the wide geographical areas into a network, or to connect different networks such as LANs into a single network, and all that by using different media such as telephone lines, cables and radio waves.  Some WANs are specifically built for a single organization and are often private, but there are also WANs build by ISPs that provide LANs with access to internet. There are different technologies that are used to establish successful WAN. Most often type way in which WAN is built is using ‘leased lines’. It is very expensive way where we have communicating circuit between multiple locations as stated in the contract. There is a router which connects LANs at both ends, and the established circuit line is always active.
Similar to with LANs,  ‘packet switching’ is also another way of setting up WANs. Another way is ‘cable modem’ which is very common all over the world. It is a type of network-bridge that uses radio waves and coaxial cable setup. Cable modems provide its users broadband internet access. 
Fiber optic communication sends pulses of infrared light through optical fiber. Light is the carrier of information, and this technology is used instead of ‘cable modems’ when there is a need of more security and less interference, but is also more expensive. 
Dial-up and Digital subscriber line can also be used to establish WAN.
<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%232/Documentation/WAN1.png)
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


## Methodology

There many possible errors and problems with each and every one of these networks, some of them are stated in the introduction, but I will just present one that can happen in **Home Area Network**. This network has becoming more popular every day, but it also has its downsides depending on the way its system is installed.
HAN's system can be centralized or decentralized. If it is centralized, all devices are connected to one controller which sends and receives data wirelessly, to and from other devices in the secured network, but it can also use wired communication. Problem is if the controller fails, the whole system fails. In the decentralized systems, there are multiple sensors connected to multiple controllers, but this technology is very robust and not so easy to install. 
<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%232/Documentation/home-area-network.jpg)
<br>


## Results
Centralized system in HANs is easy to implement since only controller needs to be programmed, but that is also the major risk, because as stated above, if the controller does not work, whole system is down. On the other hand, if the system uses wired communication, controller can be connected to a battery, so in case controller fails to operate, not all functions of the system are lost since the sensors are powered through wires and can maintain the system for enough time that user can find solution or ask for help.
## Conclusion
Topic of this project was data travelling through different types of networks, from one computer to another. This paper discussed technical necessities of each network or to be more specific, what is needed to setup a specific network successfully. Since the travel of data works similarly in different networks, for instance, WAN is has the same data traveling ways like LAN, but of course has additional ones, so the things that are the same, weren't mentioned twice. 
## Future work
With the constant developing of technologies, this paper can become outdated in years to come, and new errors and ways of breaching the network security can always occur, so these are the topics to be focused on in the future.
## References 
1. https://www.ionos.com/digitalguide/server/know-how/the-different-network-types/
2. https://sites.google.com/site/pnutpck11/lesson-4---networking-technologies-overview
3. https://laptrinhx.com/osi-model-2740957779/

 