# Day 2 — How Data Travels Across the Internet

## 1. What happens when I open a website?

When I type `www.google.com` into my browser:

1. The browser receives the URL.
2. DNS translates `www.google.com` into an IP address.
3. The browser identifies the destination server using that IP address.
4. My computer sends the traffic to my home router.
5. The router forwards the packets to my Internet Service Provider.
6. The packets pass through several routers on the Internet.
7. A TCP connection is established when TCP is used.
8. TLS protects the communication when the website uses HTTPS.
9. The browser sends an HTTP request.
10. The server sends an HTTP response containing resources such as HTML, CSS, JavaScript, and images.
11. The browser renders the webpage.

---

# 2. Packets

## What is a packet?

A packet is a small unit of data transmitted over a network.

Large messages, files, videos, or webpages are divided into smaller packets before being sent. At the destination, these packets are reassembled to reconstruct the original data.

Packets can contain:

- Web requests
- Web responses
- Images
- Videos
- Emails
- Audio
- Files

## Why does the Internet use packets?

Packets provide several advantages:

### Reliability

If one packet is lost, only that packet may need to be retransmitted instead of resending the complete file.

### Efficiency

Packets can travel through different routes depending on network conditions.

### Resource sharing

A large file does not occupy the entire network continuously. Packets from many users can share the same network infrastructure.

### Resilience

If one route is unavailable, routers can forward packets through another route.

---

# 3. Router

## What is a router?

A router is a network device that receives packets and forwards them toward their destination.

It examines the destination IP address and decides the next network device to which the packet should be sent.

## Interview answer

> A router receives packets and forwards them toward their destination by selecting the appropriate next path.

---

# 4. IP Addresses

## What is an IP address?

An IP address is a logical address used to identify a device or network interface and route data across a network.

Example:

```text
192.168.1.15
```

## Private IP address

A private IP address is used inside a local network.

My Mac currently has the private IP address:

```text
192.168.1.15
```

The main private IPv4 ranges are:

```text
10.0.0.0      → 10.255.255.255

172.16.0.0    → 172.31.255.255

192.168.0.0   → 192.168.255.255
```

Private IP addresses are not directly routable on the public Internet.

## Public IP address

A public IP address identifies a network or device on the public Internet.

The Internet normally sees the public IP address assigned to the router by the Internet Service Provider, not the private IP address of each device inside the home network.

## Difference between public and private IP addresses

> A public IP address is globally routable on the Internet, while a private IP address is used inside a local network.

The router knows both:

- Its public IP address
- The private IP addresses of the local devices

---

# 5. Default Gateway

My Mac has the address:

```text
192.168.1.15
```

My home router has the address:

```text
192.168.1.1
```

The router acts as the default gateway.

When my Mac wants to contact a destination outside the local network, it sends the packet to the default gateway.

---

# 6. DNS

## What is DNS?

DNS means Domain Name System.

It translates a human-readable domain name such as:

```text
google.com
```

into an IP address such as:

```text
142.251.27.102
```

DNS exists because humans remember names more easily than IP addresses.

## DNS troubleshooting idea

If this command fails:

```bash
ping google.com
```

but this command works:

```bash
ping 8.8.8.8
```

the Internet connection may be working, while DNS resolution may have a problem.

---

# 7. Practical Lab — Ping

## Command

```bash
ping google.com
```

## Observation

The system resolved `google.com` to:

```text
192.178.194.113
```

Then it sent ICMP echo requests and received replies.

Example:

```text
64 bytes from 192.178.194.113: icmp_seq=0 ttl=110 time=47.114 ms
```

## Meaning of the fields

### `64 bytes`

The size of the received response.

### `icmp_seq`

The sequence number of the ICMP request.

### `ttl`

The remaining Time To Live value of the packet.

### `time`

The round-trip time between my computer and the destination.

Most responses were received in approximately:

```text
46–50 ms
```

---

## Command

```bash
ping 8.8.8.8
```

## Observation

No domain-name resolution was necessary because the destination was already provided as an IP address.

The round-trip time was approximately:

```text
42–45 ms
```

---

# 8. Practical Lab — ifconfig

## Command

```bash
ifconfig
```

## Observation

I found the following network configuration:

```text
inet 192.168.1.15
netmask 0xffffff00
broadcast 192.168.1.255
```

### IP address

```text
192.168.1.15
```

This is my Mac's private IPv4 address.

### Netmask

```text
0xffffff00
```

This is the hexadecimal representation of:

```text
255.255.255.0
```

### Broadcast address

```text
192.168.1.255
```

This address can be used to communicate with all devices on the local subnet.

---

# 9. Practical Lab — Traceroute

## Command

```bash
traceroute google.com
```

## Output summary

Google resolved to:

```text
142.251.27.102
```

The first hops were:

```text
1  192.168.1.1
2  41.226.48.73
3  172.27.0.2
4  193.95.96.108
5  193.95.0.91
6  * * *
7  195.22.197.16
8  195.22.218.101
9  72.14.243.190 / 74.125.51.148
10 108.170.255.203 / 192.178.99.215
```

## Interpretation

### Hop 1

```text
192.168.1.1
```

This is my home router and default gateway.

### Hop 2

```text
41.226.48.73
```

This is likely one of the first routers in my Internet Service Provider's network.

### Hop 3

```text
172.27.0.2
```

This is a private IP address used inside the provider's internal infrastructure.

### Hops 4 to 8

These are intermediate routers belonging to the ISP or transit networks.

### Hops 9 and 10

The packet is likely entering or travelling inside Google's network.

---

# 10. Why does Google have several IP addresses?

Traceroute displayed:

```text
google.com has multiple addresses
```

Earlier, `ping google.com` resolved Google to:

```text
192.178.194.113
```

Later, traceroute resolved Google to:

```text
142.251.27.102
```

This is normal.

Large services such as Google use:

- Many servers
- Load balancing
- Geographic distribution
- Redundancy
- Content delivery infrastructure

DNS may therefore return different IP addresses at different times.

---

# 11. Why are there three response times per hop?

Traceroute usually sends three probes for each hop.

Example:

```text
1  192.168.1.1  29.410 ms  1.458 ms  1.257 ms
```

The three values represent the round-trip times of three different probes.

A slower first value may be caused by:

- Temporary Wi-Fi delay
- Router processing
- Network congestion
- Low priority given to diagnostic packets

---

# 12. What does `* * *` mean?

Example:

```text
6  * * *
```

This does not necessarily mean that the connection failed.

It means that the router did not send a traceroute response within the expected time.

Possible reasons include:

- A firewall blocked the response
- The router was configured not to answer
- The router limited diagnostic traffic
- The response packet was lost

Since later hops answered, the traffic continued successfully.

---

# 13. Why can one hop show different IP addresses?

Example:

```text
72.14.243.190
74.125.51.148
72.14.243.190
```

Traceroute sent three probes, and one probe may have followed a different route.

Large networks use load balancing to distribute traffic among several routers.

This improves:

- Performance
- Availability
- Reliability

---

# 14. TTL and How Traceroute Works

TTL means Time To Live.

Every IP packet contains a TTL value.

Each router that forwards the packet decreases the TTL by one.

When the TTL reaches zero, the router discards the packet and may send an ICMP response to the sender.

Traceroute uses this mechanism:

1. It sends a packet with TTL = 1.
2. The first router decreases it to zero and responds.
3. It sends another packet with TTL = 2.
4. The second router becomes the one where TTL reaches zero.
5. It repeats the process with larger TTL values.

This allows traceroute to discover the routers one hop at a time.

## Interview answer

> Traceroute discovers the path to a destination by sending packets with progressively increasing TTL values. Each router where the TTL expires may return an ICMP response, revealing that hop and its approximate round-trip time.

---

# 15. NAT

NAT means Network Address Translation.

My Mac uses a private address:

```text
192.168.1.15
```

This private address is not visible on the public Internet.

When my Mac sends traffic outside the local network, the router translates the private source address into the router's public IP address.

Simplified example:

```text
Mac private IP
192.168.1.15

        ↓ NAT

Router public IP
Publicly routable address

        ↓

Internet
```

When the reply returns, the router uses its translation information to send the response back to the correct private device.

NAT allows several devices inside one home network to share one public IPv4 address.

---

# 16. Important Interview Questions

## Q1: What is a packet?

> A packet is a small unit of data transmitted across a network. Large data is divided into packets before transmission and reassembled by the destination.

## Q2: Why does the Internet use packets?

> Packets improve reliability, efficiency, resource sharing, and resilience. If one packet is lost, only that packet may need to be retransmitted.

## Q3: What is the role of a router?

> A router receives packets and forwards them toward their destination based on the destination IP address and its routing information.

## Q4: What is the difference between a public and private IP address?

> A public IP address is globally routable on the Internet, while a private IP address is used inside a local network and is not directly routable on the public Internet.

## Q5: What is DNS?

> DNS translates domain names into IP addresses so that devices can locate servers on a network.

## Q6: What is a default gateway?

> A default gateway is the router to which a device sends traffic when the destination is outside the local network.

## Q7: What is NAT?

> NAT translates private IP addresses into a public IP address and allows multiple devices on a local network to share one public IPv4 address.

## Q8: What does traceroute do?

> Traceroute reveals the sequence of responding routers between a source and destination by sending probes with increasing TTL values.

## Q9: What does `* * *` mean in traceroute?

> It means that the router did not respond to the traceroute probe in time. It does not necessarily mean that the route is broken.

## Q10: Why can Google resolve to different IP addresses?

> Google uses many distributed servers, load balancing, and redundancy, so DNS may return different IP addresses depending on location, load, and time.