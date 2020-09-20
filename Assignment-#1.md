# Wi-Fi Vulnerability

## Abstract
This project serves to provide general information about wireless networks, or to be more specific - Wi-Fi. This project will also offer the most important information about Wi-Fi which include: What is Wi-Fi, how Wi-Fi developed over time, and how does it work. Finally, this project will focus on user's security when connecting to Wireless access points and what can a user do in order to protect himself and his data from the KRACK attacks.
## Introduction
It is said that human beings have some biological needs such as: oxygen, food, shelter, clothing; that they need to have available in order to survive. Though it certainly is not a biological need, Wi-Fi has become so available in today's world that it can be considered a necessity. Although Wi-Fi has a huge amount of benefits and makes our life easier, there are still some flaws that need to be addressed. Focus of this project will be towards one of the downsides of Wi-Fi/WAP2 protocols, or more specifically, vulnerability of user's personal information and data to KRACK attacks. By using this method, attackers can read information that was previously assumed to be safely encrypted as long as they stay in range of the Wi-Fi network.
## Methodology
Research part of this project has already been done by people/organizations stated in the references. Data from those researches have been chosen and interpreted carefully so that even the users who are not too familiar with network technologies can understand it.
In order for every Wi-Fi user to at least begin to understand the importance of this topic, a user must first learn basic things about Wi-Fi.
Wi-Fi is a part of wireless network protocols and it is a technology which uses radio waves to allow users to wirelessly connect to the internet. The term “Wi-Fi” is a trademark of the Wi-Fi Alliance.  That is a non-profit organization that makes sure that all Wi-Fi products meet the IEEE’s 802.11 wireless standards. These protocols and standards started developing in 1997. This is the time when developers gave them the **"802.11"** name. Over the course of time it developed with slight variation in the name and in 2019. it reached its current peak **"802.11ax"** also known as **"Wi-Fi 6"**.
MU-MIMO, Multiple User Multiple In-Multiple Out is the major advantage of Wi-Fi 6. This means that Wi-Fi uses multiple antennas to communicate with multiple channels at once, allowing the router to not only communicate to multiple devices at once, but also gave those devices ability to respond at the same time.
Second term that a user needs to know about is **WPA2**. WPA2 stands for "Wi-Fi Protected Access II" and it is as well a security protocol of the Wi-Fi Alliance. WPA2 protects virtually all secured Wi-Fi networks. It uses strong encryption to protect communications between a user’s device and the device providing the Wi-Fi. This is meant to stop anyone who can/might intercept the communication from making sense of the captured data.
Exactly those WPA2 protocols are the platform which KRACK attacks tend to exploit. The weaknesses of WAP2 were discovered by Mathy Vanhoef at the KU Leuven, Belgium. At the time, he was doing another research when he began to question the "4-way handshake" method, which was even proven secure for a long time. This method is used by every Wi-Fi network which is protected by WPA2.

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

 