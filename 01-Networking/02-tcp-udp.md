# Day 3 — TCP, UDP and the Three-Way Handshake

## 1. TCP

TCP stands for **Transmission Control Protocol**.

TCP is a transport-layer protocol that provides reliable and ordered communication between devices.

TCP is used when losing data is not acceptable.

Examples:

- HTTP
- HTTPS
- SSH
- Email
- File transfers

---

# 2. Why TCP Exists

Without TCP, data could be:

- Lost
- Duplicated
- Received in the wrong order

TCP solves these problems using:

- Connection establishment
- Sequence numbers
- Acknowledgments
- Retransmissions

---

# 3. TCP Three-Way Handshake

Before two devices exchange application data, TCP establishes a connection.

The handshake is:

```text
Client                         Server

SYN -------------------------->

              <--------------- SYN + ACK

ACK -------------------------->
```

## Step 1 — SYN

The client sends a SYN packet.

SYN means:

**Synchronize**

The client is asking to start a TCP connection.

Example:

```text
Client:
Can we communicate?
```

---

## Step 2 — SYN + ACK

The server replies with:

```text
SYN + ACK
```

ACK means:

**Acknowledgment**

The server confirms that it received the request and is ready to communicate.

---

## Step 3 — ACK

The client sends an ACK.

At this point, the TCP connection is established.

The application can now start exchanging data.

---

# 4. Why Do We Need the Three-Way Handshake?

The handshake helps verify that:

- The client can reach the server.
- The server can reach the client.
- Both sides are ready to communicate.
- TCP sequence numbers can be synchronized.

It avoids sending application data before a valid connection is established.

---

# 5. Sequence Numbers

TCP uses sequence numbers to keep track of transmitted data.

Example:

```text
Packet 1
Packet 2
Packet 3
Packet 4
```

If Packet 3 is lost, the receiver can detect that some data is missing.

TCP can then retransmit the missing data.

Sequence numbers also help TCP reconstruct data in the correct order.

---

# 6. Acknowledgments

TCP uses acknowledgments to confirm received data.

ACK means:

```text
I successfully received data up to this point.
```

If expected data is not acknowledged, TCP may retransmit it.

This is one of the reasons TCP is reliable.

---

# 7. What Happens if a Packet Is Lost?

Example:

```text
Packet 1  -> received
Packet 2  -> received
Packet 3  -> lost
Packet 4  -> received
```

The receiver detects that data corresponding to Packet 3 is missing.

TCP can cause the sender to retransmit the missing data instead of resending the entire communication.

---

# 8. Why TCP Is Slower Than UDP

TCP has additional mechanisms such as:

- Handshakes
- Sequence tracking
- Acknowledgments
- Retransmissions
- Flow control
- Congestion control

These mechanisms improve reliability, but they add overhead.

---

# 9. UDP

UDP stands for:

**User Datagram Protocol**

UDP is also a transport-layer protocol.

Unlike TCP, UDP does not establish a connection before sending data and does not guarantee delivery or ordering.

UDP favors speed and low latency.

---

# 10. TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable | Best effort |
| Ordered delivery | No ordering guarantee |
| Retransmits lost data | Normally does not retransmit |
| More overhead | Less overhead |
| Higher reliability | Lower latency |

---

# 11. When Is TCP Used?

TCP is useful when data must arrive correctly.

Examples:

```text
HTTPS
HTTP
SSH
Email
File transfers
```

For example, if part of a bank transaction were lost, that would be unacceptable.

---

# 12. When Is UDP Used?

UDP is useful when low latency is more important than perfect delivery.

Examples:

```text
Online games
Voice calls
Video calls
Live streaming
```

For example, during a live video call, it is often better to lose one old packet than to pause the whole call waiting for it.

---

# 13. TCP Connections and the 4-Tuple

A TCP connection can be identified using four values:

```text
Source IP
Source Port
Destination IP
Destination Port
```

This is called the:

**TCP 4-tuple**

Example:

```text
192.168.1.15:51542
        ↓
142.251.27.102:443
```

This means:

```text
Source IP:
192.168.1.15

Source Port:
51542

Destination IP:
142.251.27.102

Destination Port:
443
```

The destination port `443` suggests HTTPS.

---

# 14. How Can a Server Handle Many Users?

Imagine many users connecting to the same server:

```text
User A
192.168.1.15:51000
        ↓
Google:443

User B
41.100.20.5:52000
        ↓
Google:443

User C
197.10.30.9:53000
        ↓
Google:443
```

All users can connect to the same server port because each TCP connection has a different 4-tuple.

The server can therefore distinguish each connection.

---

# 15. Socket

A socket is a software endpoint used by an application for network communication.

A server may listen on:

```text
IP address + port
```

For example:

```text
142.251.27.102:443
```

Thousands of clients can connect to that server socket while having different source IP addresses and source ports.

---

# 16. Practical Lab — Manual HTTP Connection

## Command

```bash
nc google.com 80
```

If the connection opens, an HTTP request can be typed manually:

```text
GET / HTTP/1.1
Host: google.com
```

Then press Enter twice.

This demonstrates that HTTP is a text-based application protocol transmitted over a transport connection.

To exit:

```text
Ctrl + C
```

---

# 17. Security Connection — SYN Flood

The TCP handshake can also be abused.

A normal handshake is:

```text
Client -> SYN
Server -> SYN + ACK
Client -> ACK
```

In a SYN flood attack, an attacker sends many SYN requests but does not complete the final ACK.

Simplified example:

```text
Attacker -> SYN
Server   -> SYN + ACK

Attacker -> no final ACK
```

The server may keep resources reserved for many incomplete connections.

If enough incomplete connections accumulate, legitimate users may have difficulty connecting.

This is a type of denial-of-service attack.

---

# 18. Important Interview Questions

## Q1: What is TCP?

> TCP is a reliable transport-layer protocol that provides ordered and error-checked communication between two endpoints.

## Q2: What is the TCP Three-Way Handshake?

> The client sends SYN, the server replies with SYN-ACK, and the client responds with ACK. After this exchange, the TCP connection is established.

## Q3: What does SYN mean?

> SYN means synchronize. It is used when initiating a TCP connection.

## Q4: What does ACK mean?

> ACK means acknowledgment. It confirms that data or a connection request was received.

## Q5: Why does TCP use sequence numbers?

> Sequence numbers allow TCP to track data, detect missing data, preserve ordering, and retransmit missing information.

## Q6: What happens when TCP data is lost?

> TCP detects missing data through its acknowledgment and sequence mechanisms and retransmits the missing data.

## Q7: Why is TCP slower than UDP?

> TCP adds reliability mechanisms such as connection establishment, acknowledgments, retransmissions, ordering, flow control, and congestion control.

## Q8: Give examples of TCP applications.

> HTTPS, HTTP, SSH, email, and file transfers commonly use TCP.

## Q9: Give examples of UDP applications.

> Voice calls, video calls, online games, and some live-streaming traffic can use UDP.

## Q10: How does a server distinguish many TCP connections?

> A TCP connection is identified by its source IP, source port, destination IP, and destination port, called the TCP 4-tuple.

---

# 19. My Own Explanation of the Three-Way Handshake

The TCP Three-Way Handshake happens before two devices start exchanging data.

First, the client sends a SYN to ask for a connection.

Then, the server responds with SYN-ACK to confirm that it received the request and is ready.

Finally, the client sends ACK.

After these three steps, both devices know that the other side is reachable and ready, so data transmission can begin.