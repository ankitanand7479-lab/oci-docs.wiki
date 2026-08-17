ICMP(Internet Control Message Protocol) is the internet's built-in status reporting and diagnostic system. If IP is the postal worker carrying letters across the globe, ICMP is the automatic tracking and incident report system. It does not carry user data like web pages, videos, or text messages; instead, it communicates operational information between routers and devices.

## How ICMP Works in the Network Stack

ICMP operates at the Network Layer (Layer 3) of the OSI model alongside IP. Unlike TCP or UDP, ICMP does not use port numbers (like port 80 for HTTP or 443 for HTTPS) because it isn't meant to deliver data to a specific app. Instead, ICMP headers are wrapped directly inside standard IP packets, letting routers and computers talk directly about network health and path conditions.