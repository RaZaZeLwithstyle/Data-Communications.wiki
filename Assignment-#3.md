# Network Congestion
## Abstract
This assignment will provide basic information on what is network congestion, show some examples, and furthermore provide possible solutions from future network congestion problems.
## Introduction
**Network congestion** occurs as a problem in a situation where a network node becomes so overwhelmed with traffic, meaning that it carries more data than it could possibly handle at the same time and therefore reduces the quality of service causing problem to users/admins. In other words, when network is congested, the more data a user is trying to send, the less amount of the data is successfully sent.
<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%233/Documentation/what%20is.jpg)
<br>
The main reason why network congestion happens lies in the design of the internet itself. The traffic that circulates over the internet is controlled by **BGP** (which stands for 'Border Gateway Protocol'). This is an algorithm whose primary function is to locate the shortest path of file transfer. But so it happens that the shortest path sometimes is not the quickest one. During certain hours of the day, when traffic is not that high, its less likely that network congestion will affect users much, but it comes a time of the day when there is an increase in the number of users sharing same paths and using the same portion of bandwidth which causes increase in latency, or to put it more simple, lowers the speed of the network. 
Timeouts and packet loss are also issues related to network congestion.
To understand the issue of network congestion properly, one must first also understand latency, throughput, and bandwidth, which are all closely related to it. **Latency** can closely be referred to as the speed of the network and it is measured in milliseconds. The higher the latency is, the slower the network is. **Throughput** measures how much data makes it successfully from source to destination in a given amount of time, whereas the bandwidth measures capacity, but in a specific way. It measures how much data could be transferred from source to destination in a certain amount of time if the conditions were ideal. On one hand, we have throughput which directly measures speed, and on the other, we have bandwidth which is related to speed, but only indirectly. 
<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%233/Documentation/example.png)
<br>  


## Methodology
Some most common causes of congestion are: Over-subscription, Poor network design/misconfiguration, Over-utilized devices, Faulty devices, Security attacks.
**Over-subscription** is a case, like mentioned above, where network is supposed to handle more traffic than it is capable of handling in a given time frame. Easiest way to combat this issue is by purchasing more bandwidth from network provider. Another thing that can be useful is implementing QoS (Quality of Service) features, which are used to make sure that most important applications can still function even if network becomes congested.
That is why we witness a repeating situation where internet speed and connection are better during the night, or to be more precise, out of the 'busy' hours which are considered to be during the working hours of a day.
**Poor network design** is a more serious problem than over-subscription since it causes a decrease in performance. But on the other hand, it doesn't happen so often like over-subscription does. Issues with poor network design are somewhat more difficult to fix, because most of the time the network is still in use, so changes must be made step by step, not all at once.
**Over-utilized devices** problem relates mostly to routers and switches, which are also designed to handle a certain amount of network throughput. So if traffic becomes high through a device like that, it means that the device will be over-utilized. Consequences of that are higher CPU utilization and with that - packet drops, which ultimately leads to congestion on the network.
Faulty devices need to be replaced, whereas over-utilized devices should be tested and replaced if it means that they can improve the features of the system.
**Security attacks** can also affect network congestion in form of viruses, malware, and probably most common Denial of Service (DoS) attacks.
<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%233/Documentation/dos.png)
<br>
 All types of attacks should be combated as soon as they are discovered, that is why monitoring and understanding the capabilities of your network is key, because if you understand what your system can do, you will notice changes in traffic quickly with the help of the existing software such as the one that company "Software Winds" offers. 
Software like this keeps track of congestion in your network by providing information on the possible causes, troubleshooting, performing congestion tests and most importantly provides additional layer of security.
<br>
![](https://github.com/RaZaZeLwithstyle/Data-Communications/blob/master/Assignment%20%233/Documentation/solarwinds.png)
<br>
Still, one must be aware that network congestion can still happen in the well designed networks, so it is fair to say that it is impossible to fully get rid of it, but we can maintain and lower it.


## Results
While there are many events that can lead to congestion in network, in Methodology some of the most common causes of congestion were presented. Over-subscription, Poor network design/misconfiguration, Over-utilized devices, Faulty devices, and Security attacks. While network congestion is a repeating problem, it is important to know that all these problems have a possible solution of their own, which are presented in more detail in methodology of this assignment.
## Conclusion
This assignment served to provide the basic information on network congestion, what is it, how does it happen, and what are the main causes of it. Furthermore, it emphasized the need to monitor and control it constantly, in a way suitable/affordable for you or your business. Some issues have been presented and possible solutions provided.
## Future work
As stated in this project, despite the best efforts, network congestion cannot be eliminated for good, so the future work can be focused on finding even better ways of preventing and controlling network congestion.
## References 
1. https://www.solarwinds.com/netflow-traffic-analyzer/use-cases/network-congestion
2. https://tools.ietf.org/html/rfc896
3. https://www.sandvine.com/hubfs/downloads/archive/whitepaper-network-congestion-management.pdf
4. https://www.pcwdld.com/network-congestion

 