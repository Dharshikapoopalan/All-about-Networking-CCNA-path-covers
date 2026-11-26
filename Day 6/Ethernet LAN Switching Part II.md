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
