When we configured IP addresses, we talked about router interfaces a little bit. 

```
  show ip brief
```
Command to check the Layer 1 and Layer 2 status of the interface. How router interfaces are disabled by default with shutdown command. 

**Now let's look at switch interfaces.**

We're going to talk about Layer 1 characteristics of these interfaces, such as speed and duplex. 

Things we will cover
  - Interface speed and duplex.
      - Speed: represents data rate in bits per second, such as 10,100, or 1000 megabits per second.
      - Duplex: refers to whether a device can both send and receive data at the same time.
  - Speed and duplex autonegotiation.
      - Autonegotiation: Which allows two devices to negotiate speed and duplex settings without us having to manually configure them.
  - Interface status.
  - Interface counters & errors.
      - Cisco devices keep various counters regarding the traffic that passes through them.  (Such as how many errors have occured).
   
<img width="609" height="387" alt="image" src="https://github.com/user-attachments/assets/4a4d6015-466d-4252-8667-cda98064e11b" />

  What is the big difference that stands out here?
  - The router has 8 SFP interfaces for fiber optic cables, and then a few RJ45 interfaces for the console port.
  - The switch, on the other hand, has 4 SFP interfaces, plus forty-eight RJ45 interfaces.
  - This is because switches are used to connect end hosts.
  - This Catalyst switch might have 48 PCs connected to the RJ45 ports, and then connect to a router with the SFP fiber optic ports. 
