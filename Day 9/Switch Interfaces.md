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
      - Cisco devices keep various counters regarding the traffic that passes through them.  (Such as how many errors have occurred).
   
<img width="609" height="387" alt="image" src="https://github.com/user-attachments/assets/4a4d6015-466d-4252-8667-cda98064e11b" />

  What is the big difference that stands out here?
  - The router has 8 SFP interfaces for fiber optic cables, and then a few RJ45 interfaces for the console port.
  - The switch, on the other hand, has 4 SFP interfaces, plus forty-eight RJ45 interfaces.
  - This is because switches are used to connect end hosts.
  - This Catalyst switch might have 48 PCs connected to the RJ45 ports, and then connect to a router with the SFP fiber optic ports. 

**Network Topology**

  <img width="799" height="456" alt="image" src="https://github.com/user-attachments/assets/6e9d8f5b-2d25-49be-b637-a2c9e28d67b0" />

  - What is the Netmask of the Network address here?
  - Maximum number of hosts in the network:
  - Network broadcast address:
  - First usable address of the network:
  - Last usable address of the network:

  <img width="911" height="390" alt="image" src="https://github.com/user-attachments/assets/a5910161-5b90-453a-81ff-2badcafd7b32" />

    - We haven't done any configuration yet.
    - We can see the difference between Cisco routers and switches. 
    - Router interfaces are administratively disabled by default, meaning they have a 'shutdown' command applied.
    - Switch interfaces, however, are different. 
    - They don't have the shutdown command applied, so if we connect them to another device, they will usually be in the up/up state with no configuration required. 
    - Now the IP addresses are unassigned, and it will remain that way because these are Layer 2 switch ports; they don't need an IP address. 
    - The concept of MULTILAYER SWITCHING, where you actually DO assign IP addresses to switches, we will discuss in a future lesson. 
    - When we take a look at the other interfaces, keep in mind we are ignoring VLAN 1 here in this session. 
    - These other interfaces are not connected to any other devices, so their status is down/down. 

  - down/down is different from administratively down/down. This is because of the shutdown command. 
  <img width="909" height="390" alt="image" src="https://github.com/user-attachments/assets/6c4f039b-ac40-4478-b4a4-5ea13e6264ca" />

  <img width="859" height="196" alt="image" src="https://github.com/user-attachments/assets/9444435d-f5de-4bf2-8707-0907f052adca" />

  **Show interfaces status**

  <img width="911" height="331" alt="image" src="https://github.com/user-attachments/assets/131174cb-66f0-4b11-85d3-0e75e13c033f" />

Let's look at each output field. 

- First, the **Port** field: Lists each interface.
- Next, the **Name** field: This is the description of the interface. We will configure descriptions on these interfaces and we will see that it appears here.
- Next is the **Status** field: As we see, this is different than the status field of show ip interface brief. The four connected interfaces show a status of **connected**, and the unconnected interfaces show a status of **notconnect**. There are other possible statuses; we will cover them as they come up in the future.
- Next is the **VLAN** field: Used to divide LANs into smaller LANs. As we can see, the default VLAN is 1. The only one that does not show a VLAN of 1 is F0/2, which shows trunk. (The fact that the interface connected to the other switch, SW2, is a trunk interface)
- Next is the **Duplex** field: Which indicates whether the device is capable of both sending and receiving data at the same time, which is known as full-duplex, or if it's not, which is called half-duplex. Duplex is auto by default on Cisco switches, meaning it will negotiate with the neighboring device and use full-duplex if possible. (Notice that all of the unconnected interfaces have a duplex of auto, and the connected interfaces have a duplex of **a-full**; well, the a stands for auto, and it means that it automatically negotiated a duplex of auto with the neighboring device)
- Next is the **Speed** field: which is also auto by default. (These are FastEthernet interfaces, so they are capable of speeds up to 100 megabits per second; However, they are also capable of operating at 10 megabits per second). (Auto means they can negotiate with the device they are connected to and use the fastest speed both devices are capable of) This time we see **a-100**, meaning a speed of 100 megabits per second was auto-negotiated with the neighboring device)
- **Type** field:  These are all RJ-45 interfaces for copper UTP cables, but if they were small form-factor pluggable, or SFP, modules. In this case, we see 10/100 BASE-TX, the 10/100 of course referring to the speeds at which these interfaces can operate.

**Configuring interface speed and duplex**

Auto negotiation works well, so usually we will leave it be, but let's go and manually configure the speed and duplex of an interface, F0/1, which is connected to R1.

- As we can see. Enter interface config mode, and then use the command speed.
<img width="907" height="254" alt="image" src="https://github.com/user-attachments/assets/d07b8c7c-5d26-4f56-b8ba-75057c240c38" />
<img width="850" height="347" alt="image" src="https://github.com/user-attachments/assets/d79258e3-8bc9-4a05-8331-f1a8711d4d62" />

We can check the change using the command below:

```
show interfaces status
```
<img width="912" height="360" alt="image" src="https://github.com/user-attachments/assets/4fc0f597-c740-4378-a8e8-ac58d55dd3fc" />

We can see both the configured description and the configured speed and duplex. 

- Notice the duplex is full, rather than "a-full," and the speed is 100 rather than "a-100", because they are not being autonegotiated anymore.
- Once again, normally you will keep autonegotiation on, but if perhaps there is some problem and it is not working, we should know how to manually configure the speed and duplex of an interface.

**Configure all interfaces at once**

<img width="923" height="262" alt="image" src="https://github.com/user-attachments/assets/ff1e4b61-c62e-41b8-9582-541eb77e8801" />

From global config mode, type 'interface range', and then enter the range like this: f0/5-12. This time, instead of interface config mode, we went to interface range config mode. 

- And we enter a description, and then shut down the interfaces. All at once, we get messages saying the interfaces have changed to administratively down.
- The interfaces in the range don't all have to be consecutive. For example, if we later want to enter fastethernet 0/5,6,9,10,11, and 12, but leave 7 and 8 shutdown, I can do this: **interface range f0/5 to 6, f0/9 to 12.**

<img width="874" height="452" alt="image" src="https://github.com/user-attachments/assets/89f3e686-455d-4c53-b8a9-36b5c4c052ee" />

F0/7, F0/8 - remain down. 

**Configure Switch interfaces**

<img width="927" height="370" alt="image" src="https://github.com/user-attachments/assets/0152edf7-c95b-4ec9-8de8-7f5e9e2c654c" />

This status is different than the status shown in show ip interface brief. 

Which will now be administratively down, although really they mean the same thing. 

Before looking at autonegotiation, we want to learn full & half duplex.

**Full/Half Duplex**

- Half Duplex: The device cannot send and receive data at the same time. If it is receiving a frame, it must wait before sending the frame.

- Full Duplex: The device can send and receive data at the same time. It does not have to wait.

- Clearly, full duplex is the preferred way to go. In modern networks that use switches, all devices can use full duplex on their interfaces.

**So we may be wondering where half-duplex is used.**

