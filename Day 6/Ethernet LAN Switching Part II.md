Ethernet LAN Switching Part II

  **Ethernet Frame**

<img width="1016" height="378" alt="image" src="https://github.com/user-attachments/assets/d2bfc64d-6013-4731-a230-05131fcb33eb" />

  - The preamble + SFD is usually not considered part of the Ethernet header.
  - Therefore, the size of the Ethernet header + trailer is 18 bytes (6 + 6 + 2 + 4) (When preamble + SFD is excluded)
  - The minimum size for an Ethernet frame (Header + Payload [Packet] + Trailer) is 64 bytes.
  - 64 bytes - 18 bytes (Header + Trailer size) = 46 bytes.
  - Therefore, the minimum payload (packet) size is 46 bytes.
  - If the payload is less than 46 bytes, padding bytes are added; padding bytes are all 0s.
  - Example: if you send a 34-byte packet + 12-byte padding = 46 bytes.

    **Ethernet LAN Switching** 

 - We have added IP addresses and realistic MAC addresses here.
 - When a device sends data to another device, it doesn't just include a source and destination MAC address.
 - Encapsulated within that frame is an Internet Protocol (IP) packet.
 - That IP packet includes a source and destination IP address.

For example: If PC1 wants to send data to PC3. 

<img width="412" height="175" alt="image" src="https://github.com/user-attachments/assets/dbf364e2-5c0c-48ea-a4c8-5db6c303a8f3" />

  - When we don't know the address to which we need to send a letter, we cannot send a letter like that. The destination IP is in the important data category.
  - When we send data to a destination, we enter the IP address, not the MAC address.
  - The user enters the destination PC3's IP address, but PC3 itself needs to discover the MAC address.

  - Switches are Layer 2 devices; they do not operate at Layer 3. They need to use MAC addresses, not IP addresses.
  - So PC1 wants to send data to PC3, but 1st it has to learn PC3s MAC address. To do so, it uses something called **ARP(Address Resolution Protocol)**.

    **ARP (Address Resolution Protocol)**

    <img width="926" height="468" alt="image" src="https://github.com/user-attachments/assets/36d46d51-e3d6-4c9d-9381-88261acda93a" />

    - ARP is used to discover the Layer 2 address (MAC address of a known Layer 3 address (IP address)).
    - For example, in our example here, PC1 knows PC3's Layer 3 address, 192.168.1.3, but it doesn't know the Layer 2 address, its MAC address, yet.
    - The ARP process consists of two messages:
        - **ARP Request** - The ARP request, sent by the device that wants to know the MAC address of the other device.
        - **ARP Reply** - The ARP reply, which is sent to inform the requesting device of the MAC address.
        - In our example, PC1 would send the ARP request, and PC3 would send the ARP reply.
     
    - An ARP request is sent as a broadcast Ethernet frame. (Broadcast - sent to all hosts on the network).
    - Because the Layer 2 address of the destination host is unknown, it broadcasts the request and waits for a reply from the correct device.
   
    - An ARP reply is a Unicast: sent only to one host (the host that sent the request).
    - 
