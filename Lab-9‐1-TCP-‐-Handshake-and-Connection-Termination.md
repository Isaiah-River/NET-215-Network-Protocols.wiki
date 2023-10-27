# Main Lab
### Overview
For this lab we familiarized ourselves with the TCP handshake and connection termination process by analyzing packets with Wireshark.
### Part 01 - Capturing the handshake
To begin the lab I had to capture the a packet with Wireshark. In order to do this I started a capture on the ethernet, and then inside and incognito window I attempted to connect to `95.216.26.30`. After this I stopped my capture and used the filter `ip.addr==95.216.26.30` to filter for the captured packets relating to this connection.

![image](https://github.com/Isaiah-River/NET-215/assets/122812369/8a8cb524-79c8-4b2e-b4c0-7e23114ec729)

### Part 02 - Analyzing the TCP handshake
After this we first analyzed the SYN packet noting the source and destination ports.

![image](https://github.com/Isaiah-River/NET-215/assets/122812369/03bd237c-1d36-4c32-b333-7fe5b4f401b0)

After this we analyzed the sequence number for the SYN packet. In order to do this I had to turn off relative sequence number by right clicking my packet > Protocol Preference > Transmission Control Protocol > Uncheck Relative Sequence Numbers.

![image](https://github.com/Isaiah-River/NET-215/assets/122812369/f5b83c15-598f-41ae-a9eb-7eb4d759dec7)


![image](https://github.com/Isaiah-River/NET-215/assets/122812369/9d5ce4dc-ea8d-48bc-8924-548f3cef268e)

After this we looked at the SYN, ACK packet noting the Sequence and Acknowledgement numbers.

![image](https://github.com/Isaiah-River/NET-215/assets/122812369/3b61ab85-5f93-4b54-bc2c-6f1d8e0c8f2e)

Finally we looked at the ACK packet.

![image](https://github.com/Isaiah-River/NET-215/assets/122812369/abd28529-f35d-48b8-9c63-1573f5b25853)

### Part 03 - Analyzing the TCP Connection Termination

To analyze the TCP connection termination process I had to repeat similar steps to before, with the difference of making sure I capture packets after closing my connection to `95.216.26.30`. After capturing my packet I took a screenshot of the 3 or four packets showing the termination process.

![image](https://github.com/Isaiah-River/NET-215/assets/122812369/ac9c1ec8-ddaa-4fed-8beb-1bb72b95ec09)

I then reenabled relative sequence numbers.

![image](https://github.com/Isaiah-River/NET-215/assets/122812369/37c63c4c-ef16-44ae-b6f4-976b9a0352ba)

I then analyzed the bytes sent between the server and the browser.

![image](https://github.com/Isaiah-River/NET-215/assets/122812369/06de8406-1c92-40a5-9b31-058ba308e9d6)

 