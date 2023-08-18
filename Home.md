## Understanding DHCP protocol

Begin by opening the Windows Command Prompt application. Type “ipconfig /release”.


![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/dee5ad1c-e873-4f47-af42-adf305f08f1d)


## Open the captured traffic file and given pcap file “dhcp”in Wireshark to answer the following questions.

a. Are DHCP messages sent over UDP or TCP?

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/0f34b61f-4d17-46b6-8314-896e8c861062)

b. Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/826504f3-67e9-42dc-b825-10832879ec1f)


c. What is the link-layer (e.g., Ethernet) address of your host?

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/d39e7549-eefd-41e9-b25f-ac29ea49babb)

d. What values in the DHCP discover message differentiate this message from the DHCP request message?

DHCP Request packet

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/32fee4ce-1220-4f06-9a02-a2e2168eb519)

DHCP Discover Packet

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/725f02f2-2cd0-47af-8caa-ee442181ac62)


e. What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/412bf73a-2f8f-4464-81f9-26df1a514bc0)

_The purpose of the transaction id field in DHCP is to differentiate request made by the user. Here first set of Discover/offer/Request/ACK has same transaction id which indicates all four packets deals with same request. The second four set of packets has another Transaction id. This indicates that these packets deals with the request which is different from previous one._

f. A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.

_Both client and server use the broadcasting address as the destination address in four(Discover/Offer/Request/ACK) packets. Here address of client is taken as 0:0:0:0 (which means any address) and the broadcasting address is 255:255:255:255._

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/97baa823-c230-4ac9-87a6-71fc7bd4c228)


![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/496b6ef5-9877-4756-af4e-c300d8e2b387)


![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/4ab8ff6c-0743-4810-95e7-b7f9e91343e5)


![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/8625b728-12ba-4541-93ab-b38118d971a2)


g. What is the IP address of your DHCP server?

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/b1397f2d-80d9-4260-bf23-37d7df274069)


h. What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/3274434b-2902-4335-bc72-213ee6f29e38)


i. In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/7f839c1d-3071-4ee2-a878-e512ad487504)


j. Explain the purpose of the router and subnet mask lines in the DHCP offer message.

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/a5e44419-ea7b-4876-8e88-925c2a55791e)

The subnet mask line tells the client which subnet mask it should use.

k. In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?

No, the client does not accpet the ip address.

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/bf17cd6e-b335-4dfe-8254-af363ee381ed)


l. Explain the purpose of the lease time. How long is the lease time in your experiment?

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/ff0d831b-5cb0-48c0-9034-357501f36c56)

The lease time in this experiment is 1 day. The purpose of this is the amount of time the DHCP server assigns an IP address to a client.



m. What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?

A DHCP release message is sent by the client to cancel the lease on an IP address given to it by the DHCP server, it does sends an acknowledgement of receipt and incase it gets lost then it will continue to run until the lease expires.



n. Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets.

![image](https://github.com/adithya-9801/Assignment_5/assets/103358857/34e2d93d-670e-4f9e-8671-89bd13a2f205)


