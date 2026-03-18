

## Data Communications ( DC )
Data communications are the exchange of data between two devices via some form of transmission medium such as a wire cable.  The effectiveness of a data communications system depends on four fundamental characteristics:
- **Delivery**: The system must deliver data to the correct destination. (intended reciever)
- **Accuracy**: The system must deliver the data accurately. (shouldn't be altered in transmission )
- **Timeliness**: The system must deliver data in a timely manner. Data delivered late are useless.
- **Jitter**: refers to the variation in the packet arrival time. It is the uneven delay in the delivery of audio or video packets.


### Components of DC
- **Message**: is the information (data) to be communicated.
- **Sender**: is the device that sends the data message.
- **Receiver**:  is the device that receives the message.
-  **Transmission medium**: is the physical path by which a message travels from sender to receiver.
- **Protocol**:  is a set of rules that govern data communications. It represents an agreement between the communicating devices.


### Data Representation
Information today comes in different forms such as

**Text**
In DC, computers don't "see" letters; they see **bit patterns** (sequences of 0s and 1s). They use a system called "Coding" to map letters to specific bit patterns. In these days, the Unicode (32 bit ) coding system is the most prevalent, which is designed to represent every symbol in every language, special characters and emojies.

**Numbers**
Numbers are also represented by bit patterns. But unlike texts, numbers are directly converted to binary numbers.

**Images**
Images too are represented by bit patterns. They are simply a matrix of pixels, where each pixel is a  small dot. The number of pixels determine the resolution. Higher number of pixels, more resolution.

The number of bits each pixel holds dictates the number of possible colors we can represent in that pixel. For example, if we have a simple black and white image, each pixel only has to hold either of the two possible colors: black and white. So the two bit patterns that a pixel can hold are 1 and 0. But the world as we know it isn't black and white. There are gazzilion number of colors us, human being, can recognize. So to accommodate all those numbers, we increase the number of bits each pixel can hold. 

**RGB** is one of the color systems by which we can represent a  color in each pixel. Its composed of red, green and blue values, each ranging from 0 to 255. So for example, a red color can be represented by the RGB value of (255, 0, 0). When we convert this value to binary number, we get a 24 bit number. Since its hard for humans to read 24 bit binary numbers, we usually convert that to Hexadecimal number, shortening the representation into only 6 characters. Hence the red color, in hex, becomes FF 00 00 ( or more commonly #ff0000).

**Audio**
Audio refers to the recording or broadcasting of sound or music. Audio is by nature different from text, numbers, or images. It is continuous, not discrete.

**Video**
Video refers to the recording or broadcasting of a picture or movie. Video can either be produced as a continuous entity (e.g., by a TV camera), or it can be a combination of images, each a discrete entity, arranged to convey the idea of motion


### Data Flow
Communication between two devices can be 

**Simplex**
In simplex mode, the communication is unidirectional, as on a one-way street. Only one of the two devices on a link can transmit; the other can only receive. Example: Keyboards and traditional monitors


**Half-Duplex**
In half-duplex mode, each station can both transmit and receive, but not at the same time. When one device is sending, the other can only receive, and vice versa. In a half-duplex transmission, the entire capacity of a channel is taken over by whichever of the two devices is transmitting at the time. Example: Walkie-talkies and CB (citizens band) radios.

**Full-Duplex**
In full-duplex mode (also called duplex), both stations can transmit and receive simultaneously. Example: Telephone


---



## Networks
A network is the interconnection of a set of devices capable of communication. In this definition, a device can be a *host*, a *connecting device* such as a router, which connects the network to other networks, a *switch*, which connects devices together, a *modem* (modulator-demodulator), which changes the form of data, and so on.


A network must be able to meet a certain number of criteria. The most important of these are

**Performance**
can be measured in many ways, including transit time  and response time. 
- Transit time is the amount of time required for a message to travel from one device to another.
-  Response time is the elapsed time between an inquiry and a response

Performance is often evaluated by two networking metrics: **throughput** (amount of data being transferred per second ) and **delay** (how much time it takes for  data to go from A to B) . We often need more throughput and less delay. But sometime having more throughput leads to even more delay

**Reliability**
is measured by the frequency of failure, the time it takes a link to recover from a failure, and the network’s robustness in a catastrophe.

**Security**
issues include protecting data from unauthorized access, protecting data from damage and development, and implementing policies and procedures for recovery from breaches and data losses.



### Physical Structures

#### Types of Connections

**Point-to-Point**
provides a dedicated link between two devices. The entire capacity of the link is reserved for transmission between those two devices.

**Multipoint**
A multipoint (also called multidrop) connection is one in which more than two specific devices share a single link.

![Pasted image 20260317160830](images/Pasted%20image%2020260317160830.png)

> [!NOTE]
> In a multipoint environment, the capacity of the channel is shared, either spatially or temporally. If several devices can use the link simultaneously, it is a spatially shared connection. If users must take turns, it is a timeshared connection.


#### Physical Topology
refers to the way in which a network is laid out physically. Two or more devices connect to a link; two or more links form a topology. The topology of a network is the geometric representation of the relationship of all the links and linking devices (usually called nodes) to one another.

##### Mesh Topology (point to point)
Every device has a dedicated point-to-point link to every other device. The term dedicated means that the link carries traffic only between the two devices it connects.

Mathematically, we need n - 1 links to connect a node to all other members of the system. So in general, we would need n(n - 1) links to form a mesh topology of n nodes. But if each link is bi-directional ( ie duplex mode), then we would only need n(n-1)/2 links. 

**Advantages**

- **No Traffic Congestion:** Dedicated point-to-point links ensure each connection carries its own data load, avoiding the bottlenecks common in shared-link networks.
- **High Robustness:** If one specific link fails, the rest of the system remains operational and can reroute data through other active connections.
- **Privacy and Security:** Because data travels along a dedicated line between the sender and receiver, it is physically isolated from other users.
- **Easy Fault Management:** Identifying and isolating problems is simple. Network managers can pinpoint the exact location of a fault and route traffic around it while fixing the cause.

**Disadvantages**

- **Complex Installation:** Since every device must connect to every other device, the initial setup and any future reconnections are technically difficult.
- **Physical Space Requirements:** The sheer volume of cabling required can exceed the available space in walls, floors, or ceilings.
- **High Cost:** The extensive hardware needed—specifically the high number of I/O ports and the total length of cable—makes it prohibitively expensive.
- **Limited Practical Implementation:** Due to its cost and complexity, it is usually reserved for critical infrastructure, such as regional telephone office backbones, rather than general LANs.


![Pasted image 20260317163022](images/Pasted%20image%2020260317163022.png)
##### Star Topology (point to point)
each device has a dedicated point-to-point link only to a central controller, usually called a hub. The devices are not directly linked to one another. If one device wants to send data to another, it sends the data to the controller, which then relays the data to the other connected device

![Pasted image 20260317163057](images/Pasted%20image%2020260317163057.png)

 **Advantages**

- **Cost-Efficiency:** It is significantly cheaper than a mesh topology
- **Easy Installation and Reconfiguration:** Adding, moving, or deleting a device is simple because it only involves one connection between that specific device and the central hub.
- **Reduced Cabling:** It requires far less cabling than a mesh topology
- **Robustness:** The failure of a single link only affects that specific device. 
- **Simplified Fault Isolation:** The central hub can be used to monitor the network, making it easy to identify and bypass defective links.
    
**Disadvantages**
- **Single Point of Failure:** If the hub fails, the whole system becomes non-functional.
- **Higher Cabling than Bus/Ring:** While it uses less cable than a mesh, it still requires more cabling than a bus or ring topology because every single node must have its own dedicated line to the center.


##### Bus Topology ( multipoint )

A bus topology, unlike mesh and start topologies, is multipoint. One long cable acts as a backbone to link all the devices in a network.

![Pasted image 20260317163511](images/Pasted%20image%2020260317163511.png)

Nodes are connected to the bus cable by drop lines (connect the device and the main cable ) and taps. A tab is hardware connector that splices into the backbone to create a metallic contact. As signals travel, energy is lost as heat, causing the signal to weaken over distance. As a result, there are strict physical limits on the **total number of taps** allowed and the **maximum distance** between them.

**Advantages**

- **Simple Installation:** The backbone cable follows the most efficient path, with nodes simply "tapping" in via drop lines.
- **Minimal Cabling:** It eliminates the cable redundancy found in star or mesh setups.

**Disadvantages**

- **Difficult Reconfiguration:** Adding new devices is tough because the bus is usually optimized for its initial setup. 
- **Lack of Fault Isolation:** Finding a break is difficult. Furthermore, a single break in the backbone cable shuts down the **entire** network
- **Physical Limits:** There are strict constraints on the number of devices and the distance between them to prevent signal loss.


Ring Topology 
In a ring topology, each device has a dedicated point-to-point connection with only the two devices on either side of it.

![Pasted image 20260317164433](images/Pasted%20image%2020260317164433.png)
**Advantages**
- **Easy Installation and Scaling:** Each node only connects to its immediate neighbors. 
- **Simplified Fault Isolation:** Since signals circulate constantly, a device that fails to receive a signal within a set timeframe can trigger an **alarm** 
- **Predictable Performance:** Traffic flows in one direction, which can help manage data flow more logically than a shared bus.


**Disadvantages**

- **Unidirectional Vulnerability:** In a basic setup, data travels in only one direction. A single break in the cable or one disabled station can **shut down the entire network**.
- **Complexity to Fix:** While identifying the fault is easy, resolving it requires "healing" the loop (sometimes using a dual-ring or specialized switches to close the break).
- **Obsolete Speed:** Once popular via IBM’s Token Ring, it has been largely phased out by modern high-speed LAN technologies like Ethernet.


| **Topology** | **Ease of Install** | **Fault Tolerance** | **Main Weakness**              |
| ------------ | ------------------- | ------------------- | ------------------------------ |
| **Mesh**     | Difficult           | High (Best)         | Very expensive/bulky           |
| **Star**     | Very Easy           | Robust (per link)   | Hub is single point of failure |
| **Bus**      | Easy                | Low                 | Backbone break kills all       |
| **Ring**     | Easy                | Low (Single Ring)   | One station can kill network   |
