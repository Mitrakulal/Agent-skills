# Examples: Computer Networks tutoring

These are original sample explanations showing how to transfer the style to a theory-heavy networking course. Confirm the learner's syllabus before treating any topic here as required.

## 1. The big story: sending a message

Imagine you send a message to a friend on another network. Your application prepares data. A transport protocol handles communication between endpoints. IP provides logical addressing and forwarding across networks. The link layer moves frames over each local link, and the physical layer carries bits as electrical, optical or radio signals.

At each layer, the protocol adds its own control information (encapsulation). At the destination, the corresponding layers interpret that information and pass the payload upward. Routers primarily forward network-layer packets across links; transport/application semantics are handled by endpoints in the basic model.

| Layer (five-layer teaching model) | Main job | Example |
|---|---|---|
| Application | Application-level services and protocols | HTTP, DNS |
| Transport | End-to-end process communication | TCP, UDP |
| Network | Logical addressing and forwarding | IP |
| Data link | Frame delivery over a link | Ethernet, Wi-Fi MAC |
| Physical | Bit transmission | Radio, copper, fibre |

Some textbooks use a four-layer TCP/IP model or the seven-layer OSI model. Follow the supplied course convention.

**Memory cue:** What is being sent? → Which process? → Which host/network? → Which next hop? → Which signals?

## 2. TCP three-way handshake

**Learner:** Why three steps? Why not two?

**Tutor:** Imagine two devices establishing a conversation. The client needs to initiate a connection; the server needs to acknowledge that request and announce its own starting sequence number; the client needs to acknowledge the server's starting sequence number too. TCP combines the server's acknowledgement and SYN into one message.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN, seq=x
    S->>C: SYN+ACK, seq=y, ack=x+1
    C->>S: ACK, seq=x+1, ack=y+1
```

The handshake establishes connection state and synchronizes initial sequence numbers in both directions. It is not a test that every future packet will arrive. SYN consumes one sequence number.

**Exam shortcut:** Request → Acknowledge and request → Acknowledge.

## 3. TCP vs UDP application question

**Question:** A video-call system prioritizes timeliness, and a file-transfer system requires complete ordered delivery. Select appropriate transport mechanisms.

**Answer:** UDP is commonly a suitable transport foundation for interactive media when delayed retransmissions are less useful than timely delivery. Applications can implement loss recovery, congestion control and other functions as needed. TCP is a natural choice for reliable ordered byte-stream transfer; it handles retransmission, ordering, flow control and congestion control. The actual protocol choice depends on application design; modern transports over UDP can also provide reliability.

| Criterion | TCP | UDP |
|---|---|---|
| Service | Reliable ordered byte stream | Datagram delivery without built-in reliability |
| Connection setup | Connection-oriented | No transport handshake required |
| Retransmission | Built in | Application responsibility if required |
| Flow/congestion control | Built in | Not built into UDP itself |

**Recall:** Reliable ordered stream vs lightweight datagrams; don't equate UDP with guaranteed low delay.

## 4. Transmission and propagation delay

**Question:** A 1,500-byte packet is sent over a 10 Mbps link, 200 km long, with propagation speed 2×10^8 m/s. Ignore queueing and processing. Find the transmission, propagation and total delay.

Transmission = size/rate = (1500×8)/(10×10^6) = 0.0012 s = 1.2 ms.

Propagation = distance/speed = 200,000/(2×10^8) = 0.001 s = 1 ms.

Total = 2.2 ms.

**Story:** Transmission is how long it takes to push all bits onto the link. Propagation is how long a bit takes to travel to the other end. A faster link reduces transmission delay; a shorter link reduces propagation delay.

## 5. CRC numerical

**Question:** Data bits 1101, generator 1011. Find the transmitted codeword using CRC (standard polynomial division over GF(2), no extra initial/final XOR).

Generator length=4, degree=3. Append three zeros: 1101000.

Perform XOR division:

```text
1101000
1011000 XOR
-------
0110000
0101100 XOR
-------
0011100
0010110 XOR
-------
0001010
0001011 XOR
-------
0000001
```

Remainder=001. Transmitted codeword=1101001. At the receiver, divide the codeword by the same generator; a zero remainder means no error was detected.

**Recall:** Append zeros → XOR divide → Append remainder → Verify.

## 6. Routing algorithms: explain the distinction

Imagine towns connected by roads with travel costs. In link-state routing, routers distribute information about links and costs, build a view of network topology, and compute shortest paths (typically with Dijkstra). In distance-vector routing, routers exchange destination-cost information with neighbours and update their estimates using a Bellman-Ford-style rule.

\[
D_x(y)=\min_{v\in N(x)}\{c(x,v)+D_v(y)\}
\]

A router chooses the neighbour that gives the lowest estimated total cost. Distance-vector protocols can suffer from slow convergence and routing loops; link-state requires topology dissemination and computation. These are general algorithm families, not a claim about every protocol implementation.

**Diagram for an exam:** draw a weighted graph of routers, then show neighbour distance tables for distance-vector or a shortest-path tree for link-state.

## 7. Quick subnetting numerical

**Question:** For IPv4 address 192.168.10.77/26, find network, broadcast, usable range and conventional host count.

Host bits = 32−26=6. Block size=2^6=64 addresses. Last-octet blocks begin at 0,64,128,192. 77 belongs to 64–127.

- Network: 192.168.10.64.
- Broadcast: 192.168.10.127.
- Usable hosts: 192.168.10.65–192.168.10.126.
- Count: 64−2=62.

**Shortcut:** host bits → block size → find block → first/last → usable range.

## 8. Theory-heavy study sequence

Start with the packet journey and the problem each layer solves. Then map the real syllabus topics to it. Teach protocol exchanges visually; compare methods by the problem they solve. Do not assume the exam requires every networking topic shown above. Prioritize the actual model-paper questions and any compulsory sections.
