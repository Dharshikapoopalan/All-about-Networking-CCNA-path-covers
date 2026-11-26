**Ethernet LAN Switching Part - 1**

We will look at how data travels through a network. This time, we will focus on Ethernet LAN switching.

<img width="840" height="313" alt="Screenshot (1099)" src="https://github.com/user-attachments/assets/7b9805ac-e395-4d45-b9a2-c160133d0af4" />

If we look at this simple network consisting of a few PCs, a switch, and a router, connected to the internet, we will be looking at how data moves between the switches and the end hosts connected to them and to their router.

How data is sent from the router to other networks will be a topic for a future module. 

**OSI Model - Physical Layer**

<img width="337" height="389" alt="image" src="https://github.com/user-attachments/assets/dfb9f9f8-8f5d-4f1e-b527-f20fd22949a1" />

  - The physical layer defines the physical characteristics of the medium used to transfer data between devices.
  - For example, voltage levels, maximum transmission distances, physical connectors, cable specifications, etc.
  - Digital bits are converted into electrical (for wired connections) or radio (for wireless connections) signals.
  - All the information in Day 2 content about cables and pin layout, etc., is related to the physical layer.
  - So we know a good amount about the physical layer, learning about copper UTP cables, fiber-optic cables, RJ-45 connectors, etc.

**OSI Model - Data-Link Layer**

<img width="337" height="389" alt="image" src="https://github.com/user-attachments/assets/bf885f9b-4e3f-4132-81bb-7e2283f6c9fd" />

  - Provides **node-to-node** connectivity and data transfer(for example, pc to switch, switch to router, router to router).
  - Defines how data is formatted for transmission over a physical medium(for example, copper UTP cables)
  - Detects and (possibly) corrects physical layer errors.
  - Uses Layer 2 addressing, separate from Layer 3 addressing.
  - IP addresses are Layer 3 addresses, not Layer 2.
  - Switches operate at Layer 2 (Here we will be discussing Ethernet LAN switching, and Ethernet involves Layer 1 and Layer 2 of the OSI model)
  - Since we have covered the Layer 1 Ethernet Standards like UTP cables, here we will be discussing Layer 2. 

Local Area Networks (LANs)

  - LAN is: There are different ways of defining a LAN, and our understanding of a LAN will become complete as we learn more and more about            networking.
  - Basically, it is a network contained within a relatively small area, like an office floor or our home network, which includes a small             geographical area.
  - **Routers are used to connect separate LANs.**

<img width="849" height="391" alt="image" src="https://github.com/user-attachments/assets/0db10910-3af9-44ae-8c26-e68c04c5a602" />

  - Looking at the above diagram, we can see there are 4 LANs.
  - Switches do not separate LANs, but adding more switches can be used to expand an existing LAN.

<img width="905" height="423" alt="image" src="https://github.com/user-attachments/assets/148a715b-15a2-4fa0-9c37-834cf10ae6e0" />

  - Devices inside the red box are part of one large LAN.
  - The blue and black boxes are the same as the devices in the red box, but instead of the switches being connected, they are connected to different router interfaces. That means they are two separate LANs.

**Sending data within LAN**

  OSI Model - PDU (Protocol Data Units)

<img width="671" height="471" alt="image" src="https://github.com/user-attachments/assets/ed25437d-c7ad-48ac-8961-2ce81417375e" />

  - The above shows the encapsulation process as data is prepared to be sent over a network.
  - At the top, the data prepared by the upper layers of the OSI model is simply called data.
  - A Layer 4 header is added & this combination of data & layer 4 header is called a segment.
  - A Layer 3 header is added to the segment & it is now called a packet.
  - Finally, a Layer 2 header & trailer are added to the packet; it becomes a frame.

  - Layer 2 PDU -> Frame
  - Layer 3 PDU -> Packet
  - Layer 4 PDU -> Segment

  - Will see how switches receive & forward frames, specifically Ethernet frames, since it's the Layer 2 protocol used in virtually every LAN in      existence today.
  - Let's take a look at the actual contents of this Ethernet header & trailer.

    <img width="918" height="312" alt="image" src="https://github.com/user-attachments/assets/fa45ba6b-478b-4415-b695-a7c6cffa432c" />

  - There are 5 fields in the header.

  **Preamble & SFD(Start Frame Delimeter)**
    
  - These are used for synchronization and to allow the receiving device to be prepared to receive the rest of the data in the frame.
  - In networking, syncing(synchronization) refers to the process of ensuring data consistency across multiple devices or systems.
  - It involves coordinating updates so that all devices maintain the same, up-to-date version of the information.
  - This ensures that when data is modified on one device, the changes are reflected on all other connected devices, preventing discrepancies &       errors.

  **Destination MAC Address**

  - The Layer 2 address to which the frame is being sent. 
  
  **Source MAC Address**

  - The Layer 2 address of the device that sends the frame.

  **Type**
  
  - It indicates the Layer 3 protocol used in the encapsulated packet, which is almost always Internet Protocol (IP ---->  Version 4 (IPv4 - 0x0800) or Version 6 (IPv6 - 0x86DD).

**L2 Trailer - FCS (Frame Check Sequence)**
  
  <img width="251" height="230" alt="image" src="https://github.com/user-attachments/assets/e53c1d98-8993-49b8-a047-5b906ccbb096" />

  - However, sometimes this is a length field, indicating the length of encapsulated data, depending on the version of Ethernet.
  - The Ethernet trailer has one field that is the FCS, which stands for frame check sequence.
  - Used by the receiving device to detect any errors that might have occurred in transmission.
  - Let's take a look at these fields in more detail:

  **Preamble**

  - Length: 7 bytes (7*8 = 56 bits)
  - It is a series of alternating 1s and 0s. (10101010 10101010 10101010 10101010 10101010 10101010 10101010)
  - The purpose of this is to allow devices to synchronize their receiver clocks. To make sure they are ready to receive the rest of the frame and the data inside. 

    **SFD(Start Frame Delimeter)**
  
  - 'Start Frame Delimiter' Length: 1 byte (8 bits)
  - Bit pattern is (10101011)
  - It indicates the end of the preamble and the beginning of the rest of the frame.

    **Destination and Source MAC addresses**
    
  - Indicate the devices sending and receiving the frame.
  - Consists of the destination and source MAC addresses
  - MAC -> Media Access Control
  - MAC address is 6 bytes (48 bits) address of the physical device. This is separate from a logical address, which is an IP address; MAC addresses are assigned to the device when it is made(can be called a **Burned-in address**)

   **Type or Length**
  
  - 2 bytes(16 bits) field.
  - Used to represent either the type of encapsulated packet or the length of the encapsulated packet.
  - A value of 1500 or less in this field indicates the LENGTH of the encapsulated packet (in bytes)
  - For example, if the value of this field is 1400, it means that the encapsulated packet is 1400 bytes in length.

  - A value of 1536 or greater in this field indicates the TYPE of the encapsulated packet (Usually IPv4 or IPv6), and the length is determined via other methods.
  - IPv4 = 0x0800 (hexadecimal - 2048 in decimal).
  - IPv6 = 0x86DD (hexadecimal - 34525 in decimal).
                                                                                                              

    **Ethernet Frame**
<img width="1023" height="324" alt="image" src="https://github.com/user-attachments/assets/850535a9-d4d8-4bdf-b3e6-6a07817b5fdf" />
  
**Frame Check Sequence**
  
  - 4 bytes (32 bits) in length.
  - Purpose: Detects corrupted data by running a "CRC" algorithm over the received data.
  - CRC -> Cyclic Redundancy Check (Cyclic codes and fact of these 4 bytes at the end of the message enlarge the message without adding any new information so they are redundant. Checks or very data for errors.)

    **Media Access Control Address**

    - 6 bytes (48 bits) physical address assigned to the device when it is made. Can be called the Burned-in Address (BIA)
    - Is globally unique.
    - The first 3 bytes are the OUI (Organizationally Unique Identifier), which is assigned to the company making the device.
    - The last 3 bytes are unique to the device itself.
    - MAC addresses are written as 12 hexadecimal characters.

    Hexa Decimal 

      - Uses 16 possible digits

<img width="1090" height="198" alt="image" src="https://github.com/user-attachments/assets/20763255-d10c-4867-bf4c-c8111995ad9f" />

      - Formats of writing MAC addresses: **AAAA.AA00.0001 / AA.AA.AA.00.00.01**

<img width="1014" height="415" alt="image" src="https://github.com/user-attachments/assets/305ee1a4-16df-4ff7-90ec-7fa34ad55e73" />

  - Each MAC address is a series of 12 hexadecimal digits. Separated by periods.
    
  - **Unicast Frame: A frame destined for a single target.**
    
  - PC1 sends the frame through its network interface card, which is connected to SW1, and SW1 receives the frame.
  - After the switch receives the frame, it looks at the source MAC address field of the frame and then uses that information to learn where PC1 is. As we can see, it adds AAAA.AA00.0001 to its MAC address table. And it associates that MAC address with its F 0/1 interface.

  - Dynamic MAC address -> Because it wasn't manually configured on the switch, the switch learned it itself.
  - Every switch will keep a MAC address table like this, and they fill the MAC address table dynamically by looking at the source MAC address of the frames it receives.
  - **** Since SW1 received a frame from Source MAC address AAAA.AA00.0001 on its F0/1 interface, it knows it can reach that MAC address on that interface and adds it to the MAC address table.

  - This is how switches dynamically learn where each device on the network is, by looking at the source MAC address of the frame.

  - A problem: Now SW1 doesn't know the destination of the frame AAAA.AA00.0003

  - **Unknown unicast frame - > A frame for which the switch doesn't have an entry in its MAC address table**
  - Because the switch doesn't know how to reach the destination, it has only one option.
  - That is to **FLOOD** the frame.
  - **Unknown unicast frame -> FLOOD**
  - Flood means to forward the frame out of all of its interfaces, except the one it received the packet on.

  - SW1 copies the frame & sends it out its F0/2 & F0/3 interfaces.
  - It doesn't send it out of its F0/1 interface, because that is the interface it received the frame on.
  - Well, PC2 ignores the packet because the destination MAC address doesn't match its own MAC address; it simply drops the packet.
  - PC3, however, receives the packet and  then processes it normally, up the OSI stack. However, unless PC2 sends some kind of reply, it stops there.
  - SW1 never receives a packet from PC3, so it can't learn PC3's MAC address and use it to populate the MAC address table.
  - So let's say PC1 sends another frame to PC3 once again; it's received by SW1, and it already knows PC1's MAC address, so it doesn't have to add it to the MAC address table again.

  - However, it still doesn't know where PC3 is, so it once again floods the frame. PC2 drops the frame, and PC3 receives it and processes it normally.
  - Now let's say PC3 then wants to send some data to PC1, maybe a reply to what PC1 sent to PC3.
  - Notice the destination and source addresses of the frame will be reversed.
  - PC3 sends the frame out of its network interface, and SW1 receives it.
  - SW1 looks at the source MAC address of the frame, and then adds it to its MAC address table, associating it with the F0/3 interface.
    
<img width="1095" height="409" alt="image" src="https://github.com/user-attachments/assets/627869e4-4e78-4755-a769-184b0ed13255" />

  - This time, however, it doesn't flood the frame. This is known as a **KNOWN UNICAST FRAME** because the destination is already in its MAC address table.
  - Whereas **UNKNOWN UNICAST FRAMES** are flooded, known unicast frames are simply forwarded to the destination.
  - PC1 then processes the frame up the OSI stack, through the de-encapsulation process.
  - On Cisco switches, dynamic MAC addresses are removed from the MAC address table after 5 minutes of inactivity.
  - So if PC1 didn't send any traffic for over 5 minutes, SW1 would remove the MAC address. To clean out the MAC address table, of course, if PC1 sent traffic again, SW1 would dynamically learn its MAC address again.  

<img width="1098" height="390" alt="image" src="https://github.com/user-attachments/assets/9208b0cb-a3a7-49dd-9b01-1d48a811ec04" />

 - Now SW1 has learned that PC1 can be reached via its F0/1 interface, but it still doesn't know where PC3 is.

 - An unknown unicast frame switch floods the unknown unicast frame except the one it received the frame from. In this case, it will flood the frame out of F0/2 & F0/3, but not F0/1 because it received the frame on F0/1.
 - PC2 drops the frame because the destination MAC address doesn't match its own MAC address.
 - Now, what will SW2 do? Well, the exact same rules apply. Just like switch 1 did, it uses the source MAC address field of the frame to dynamically learn PC1's MAC address and the interface it can use to reach PC1.

 - Note that unlike on SW1, PC1 is not actually directly connected to SW2 and enters its own MAC address table.
 - However, this is the interface that SW2 will use to reach PC1.
 - That's the meaning of the interface in the MAC address table means; it doesn't mean the device is directly connected to this interface.

 - Now SW2 received a unicast frame; that is, a frame destined for a single device. But it doesn't know how to reach that device because it is not in its MAC address table.

 - One last time, this kind of frame is called an UNKNOWN UNICAST FRAME = FLOOD; it floods it except where the frame is received.

 - It received the frame on F0/3, so it won't be flooded out of that interface, but it will be sent out of all other interfaces, F0/1 & F0/2 in this case.

 - PC4 drops the frame because the destination MAC address doesn't match its own.
 - PC3 receives the frame because the destination MAC address matches its own MAC address.
 - PC3 is going to send a reply back to PC1.
 - PC3 sends the frame out of its network interface & it is received by SW2. With the source address, it learns the Destination. 
