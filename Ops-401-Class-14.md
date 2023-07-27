## **Intrusion Detection and Prevention Systems (IDS/IPS)**

**1. List 2 differences between firewalls and an IDS?**

A firewall and an Intrusion Detection System (IDS) serve distinct roles within network security. A firewall essentially acts as a barrier, monitoring and controlling incoming and outgoing network traffic based on predefined rules. Its main role is to prevent unauthorized access from untrusted networks. In contrast, an IDS does not block traffic but instead monitors it for any suspicious activity. When such activity is detected, the IDS issues alerts. Functionally, it's like a security camera, detecting and recording anomalous behavior within the network. While both tools contribute significantly to the security of a network, they serve different purposes and are often used in tandem for comprehensive protection.


**2. Under what circumstances would you choose a network-based IDS over a host-based IDS?**

A Network-based IDS (NIDS) would be preferred over a Host-based IDS (HIDS) when you want broad coverage across a large network with varied systems. NIDS is also less intrusive as it doesn't require changes to each host, making it easier and more cost-effective to manage. Furthermore, its real-time threat detection offers immediate response capabilities. However, a mix of both NIDS and HIDS is usually used to leverage the strengths of both systems for more robust security.

**3. Name 3 major drawbacks of a NIDS?**

An Intrusion Detection System (IDS) cannot alone prevent attacks; it relies on additional security measures and expert staff for appropriate responses. Its effectiveness is also hindered by frequent false positives, demanding careful monitoring to avoid overlooking real threats. Lastly, the IDS's ability to detect new threats is contingent on the regular updating of its signature library, emphasizing the need for constant vigilance and updates in security protocols.



## References ##

https://www.rapid7.com/blog/post/2017/01/11/the-pros-cons-of-intrusion-detection-systems/