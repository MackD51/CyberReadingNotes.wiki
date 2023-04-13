#  **Reading notes for class 01**

**1. How is a hardware hack different than a software hack?**

* Hardware hacks are more difficult to pull off than software hacks but can be more devastating. 

**2. What are the two ways for spies to alter a computer’s hardware?**

* Interdiction (manipulation of devices before they reach a customer) and seeding changes from the very beginning. 

**3. Explain how the hack worked.**

* The tiny chips had been inserted during the manufacturing process that are very hard to detect without a special equipment. The implants on Supermicro hardware were able to manipulate the main operating instructions used by the server. Small bits of the operating system are stored in the temporary memory of the motherboard while waiting to get to the CPU. Thus, the placement of these tiny implants allowed them to tamper with this information in the temporary memory, inject their own code or change the order in which the CPU fetches the instructions. All these alterations could lead to very unfortunate results. The tiny code that was injected could potentially create a communication between user's device and some other unknown devices located somewhere else on the internet that had more sophisticated code as well as manipulate the user's operating system in order to accept this more complex code. All this was possible due to the implants' ability to act as a superchip that is used for remote control.

  
**4. How were investigators able to trace the chips back to the source?**

* The US Intelligence agencies were able to track these corrupted chips by reverse-tracking Supermicro's supply chain (using serial numbers, shipping invoices, etc.). Moreover US agencies performed communication intercepts, tapped and tracked informants in Taiwan and China. Finally, they were able to trace these implants to 4 subcontracting factories that produced motherboards for Supermicro. The US Intelligence agencies were able to witness the way this seeding process worked. It involved bribes or threats of plant managers by a middleman. The investigators determined that People's Liberation Army was behind this complex scheme.

Resources

Robertson, J. & Riley, M. (2018, October 4). _The Big Hack: How China Used a Tiny Chip to Infiltrate U.S. Companies_. Bloomberg. https://www.bloomberg.com/news/features/2018-10-04/the-big-hack-how-china-used-a-tiny-chip-to-infiltrate-america-s-top-companies?leadSource=uverify%20wall

# **NOTES:**

## Things I want to know more about

**Recent "Hardware Hacks" News:**

* FBI issued a warning against using free public phone chargers. These USB ports are able to infect user's devices with malware and software that could potentially give hackers an access to the user's phones, tablets and computers. This attack is known as _**"Juice Jacking"**_.

Source: https://nypost.com/2023/04/10/fbi-issues-scary-warning-about-public-phone-charging-stations/

