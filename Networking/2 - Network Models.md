
## Protocol Layering 

As we defined protocol in [1 - Introduction](1%20-%20Introduction.md) , protocol defines the rules that both the sender and receiver and all intermediate devices need to follow to be able to communicate effectively. When communication is simple, we may need only one simple protocol; when the communication is complex, we may need to divide the task between different layers, in which case we need a protocol at each layer, or protocol layering.

### An Illustrative Scenario
Imagine two friends, Maria and Anna, who are best friends each living different city than the other. So in order to communicate with each other, the decide to mail through post office. However, they do not want their ideas to be revealed by other people if the letters are intercepted. They agree on an encryption/decryption technique. The sender of the letter encrypts it to make it unreadable by an intruder; the receiver of the letter decrypts it to get the original letter.

In this scenario, one can say that the communication between Maria and Anna happens in three layers as illustrated below.

![Pasted image 20260317165723](images/Pasted%20image%2020260317165723.png)

In this three-layer communication model, Maria (Layer 3) initiates a message as if speaking directly to Ann, passing the English plaintext down to the Layer 2 machine for encryption. This ciphertext is then handed to the Layer 1 machine (a robot), which handles physical delivery by addressing an envelope and mailing it. At the destination, Ann’s Layer 1 machine retrieves the letter and extracts the ciphertext for the Layer 2 machine to decrypt; the resulting plaintext is finally passed to the Layer 3 machine, which reads the message to Ann, completing the host-to-host logical connection.

Protocol layering simplifies complex communication by breaking it into **smaller, independent tasks**. The primary advantage of this approach is **modularity**, which provides several key benefits:

- **Ease of Maintenance:** If a specific part of the process needs an upgrade—such as switching to a stronger encryption method—you only need to replace that specific "black box" (the Layer 2 machine). The other layers remain unchanged.
- **Layer Independence:** Each layer acts as a "black box" that focuses only on inputs and outputs.
- **Interoperability:** As long as two different machines produce the same output from the same input, they are perfectly interchangeable.

Protocol layering provides a critical abstraction that separates **services from implementation**, allowing a layer to be swapped or manually performed (like Maria doing the robot's job) without disrupting the rest of the stack. This structure also enables **intermediate systems**, like routers, to remain cost-effective by only implementing the lower layers necessary for data movement rather than the full, complex suite of end-system protocols.


### Principles of Protocol Layering 

**First Principle**
dictates that if we want bidirectional communication, we need to make each layer so that it is able to perform two opposite tasks, one in each direction. For example  the second layer task is to be able to encrypt and decrypt.

**Second Principle**  
 the two objects under each layer at both sites should be identical. For example, the object under layer 2 at both sites should be a ciphertext letter.




## TCP/IP Protocol Suite

TCP/IP is a protocol suite (a set of protocols organized in different layers) used in the Internet today. It is a hierarchical protocol made up of interactive modules, each of which provides a specific functionality.

![Pasted image 20260317172115](images/Pasted%20image%2020260317172115.png)

### Description of Each Layer

#### Physical Layer
The physical layer is responsible for carrying individual bits in a frame across the link. We need to remember that even though the physical layer is the lowest level, there is still a hidden layer, which is transmission media (cable or air) , under physical layer. The transmission layer doesn't carry bits. It carries electrical/optical signals. So the bits received in a frame from the data-link layer are transformed and sent through the transmission media, but we can think that the logical unit between two physical layers in two devices is a bit.

#### Data Link Layer
We have seen in [1 - Introduction](1%20-%20Introduction.md) that an internet is made up of several links connected  by routers. There may be different paths that the datagram ( Network layer's object) can use to reach its destination. Routers are responsible for choosing the best path. Once the router selects the next hop, the data-link layer encapsulates the datagram into a **frame**, adding a header with the physical **MAC addresses** required for that specific hardware link. This layer acts as a "media-independent" transporter, allowing the same IP packet to travel seamlessly across a wired Ethernet switch, a Wi-Fi connection, or a fiber-optic WAN. Depending on the link's reliability, the protocol may also provide **error detection or correction** to ensure the bits survive the physical journey between two nodes.

#### Network Layer
This layer is responsible for creating connection between source and destination. The communication here is host-to-host (end-to-end). This layer includes the mail protocol, Internet Protocol (IP) that defines the format of the packet, called a datagram.

> [!NOTE]
> When we say end-to-end, we mean that the two layers having end-to-end connection talk to each other as if there were no intermediate steps between them and  there were a  bridge directly connecting the two ends

#### Transport Layer
Just like the network layer, the logical connection in transport layer too, is end-to-end (host-to-host).  This layer gets data from the application layer and encapsulates with its own packet, called **segment** or **user datagram**, and sends it to the next logical connection, to the transport layer at the destination host. 

There are a few protocols in transport layer. The two major ones are TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) .

TCP is connection-oriented protocol that first establishes a logical connection between transport layers at two hosts before transferring data. It
- creates a logical pipe between two TCPs for transferring a stream of bytes
- provides flow control (matching the sending data rate of the source host with the receiving data rate of the destination host to prevent overwhelming the destination)
- error control (to guarantee that the segments arrive at the destination without error and resending the corrupted ones)

UDP, on the other hand,  a connectionless protocol that transmits user datagrams without first creating a logical connection. In UDP, each user datagram is an independent entity without being related to the previous or the next one (the meaning of the term connectionless).

#### Application Layer
Similar to the previous to layers we mentioned, application layer too has end-to-end connection with the other side of the aisle. To communicate, a process sends a request to the other process and receives a response. Process-to-process communication is the duty of the application layer. HTTP ( for accessing the World Wide Web), SMTP ( electronic mail service ), FTP (transfering files) , SSH and TELNET (for remote access) are some of the most widely known protocols in application layer.



### Encapsulation and Decapsulation
One of the important concepts in protocol layering in the Internet is encapsulation/ decapsulation.

![Pasted image 20260318053613](images/Pasted%20image%2020260318053613.png)

Data transmission follows a top-down **encapsulation** process at the source, where the application’s message is progressively wrapped in transport (segment), network (datagram), and data-link (frame) headers—each adding vital control information like port numbers, IP addresses, and MAC addresses. As this packet travels, **routers** perform a mid-journey "strip and re-wrap" by decapsulating the frame to inspect the network header for routing before re-encapsulating it for the next link. Finally, the destination host performs a bottom-up **decapsulation**, where each layer verifies and removes its respective header, ultimately delivering the original, error-checked message back to the application layer.


### Addressing 
Whenever there is a communication between two parties, there is always an address; In fact two addresses, for both source and destination. Since there is a logical connection between each layer,  the source layer must have the address of the destination layer. This is true of all the layers except for physical layer. Because physical layer operates with bits and bits don't have address. 

At the application layer, we have names. Names of the website ( like google.com ), names of emails ( like henok\@example.com) etc.  At transport layer, we have addresses called **ports numbers**.  Port numbers are local addresses that distinguish between several programs running at the same time. At the network layer, we have the address of the computer we are trying to reach to reach in the internet. The link-layer addresses, sometimes called MAC addresses, are locally defined addresses, each of which defines a specific host or router in a network (LAN/WAN).


### Multiplexing and Demultiplexing 
Multiplexing happens at the Transport Layer of the sending host, where the computer "packages" different application streams into a single flow. First, the Transport Layer gathers data chunks from different processes (identified by **Port Numbers**), adds a transport header to create segments or user datagrams, and passes them to the Network Layer. **This is part of a larger chain of protocol multiplexing, where the Network Layer (IP) can simultaneously accept these segments from TCP or UDP, as well as packets from other protocols like ICMP or IGMP.** The IP layer then adds its own header—containing a **Protocol field** to identify the specific transport protocol—and passes the datagram to the Data-Link layer. **Similarly, the Data-Link layer multiplexes data by accepting payloads from IP or other protocols like ARP, using a "Type" field to distinguish them.**

At the destination, the process is reversed via demultiplexing. **The Data-Link layer first inspects its "Type" field to deliver the payload to the correct Network Layer protocol.** Then, the Network Layer gets the data, **checks the Protocol field in the IP header to determine if it should go to TCP, UDP, or another module,** and passes it up. Finally, the Transport Layer inspects the Destination Port Number in each segment’s header and "delivers" each piece of data to the specific socket associated with that port.


## The OSI Model

The **OSI (Open Systems Interconnection) model** was introduced by the **ISO** in the late 1970s as a theoretical framework to standardize global network communication. While it consists of **seven distinct layers**, it functions as a model for understanding architecture rather than being a specific set of protocols like the TCP/IP suite.

## Comparison: OSI vs. TCP/IP
The primary structural difference lies in the upper layers. The OSI model includes two layers—**Session** and **Presentation**—that are absent in the TCP/IP suite. In TCP/IP, these functionalities are either handled by the transport protocols or integrated directly into the specific application software.

### Why TCP/IP Prevailed

Despite the theoretical robustness of the OSI model, it failed to replace TCP/IP for three main reasons:

1. **Timing and Cost:** TCP/IP was already widely implemented and funded by the time OSI was finalized.
2. **Incomplete Definitions:** Key protocols for the Session and Presentation layers were never fully developed or described.
3. **Performance:** Initial implementations of the OSI stack did not offer enough performance advantages to justify a massive global transition from the existing TCP/IP infrastructure.