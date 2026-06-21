## What is Subnetting?

An IP address (IPv4) consists of 32 bits, divided into four 8-bit sections called octets (e.g., 192.168.1.1).

:-Network Portion: Identifies the specific road (the network).

:-Host Portion: Identifies the specific house on that road (the device)

## The 5-Step Subnetting Method
Let's use a classic example: 192.168.1.0 /26

The /26 is the CIDR notation. It tells you that the first 26 bits belong to the network.

## Step 1: Find the Subnet Mask

A full IP has 32 bits. If 26 bits are turned "on" (1s) for the network, the remaining 6 bits are "off" (0s) for the hosts.

Binary: 11111111.11111111.11111111.11000000

Convert to Decimal: The first three octets are fully on, so they equal 255.255.255.

For the last octet, look at the position values of the bits that are turned on ($128 + 64 = 192).

Subnet Mask: 255.255.255.192

## Step 2: Calculate the Number of Subnets

To find out how many subnets you created, count how many bits you borrowed from the "default" class. 192.x.x.x is a Class C network, which defaults to 24 bits (/24).

2^2 = 4 subnets.

## Step 3: Calculate Total Hosts per Subnet

Look at the remaining "off" bits (0s) in the subnet mask. Out of 32 total bits, 26 are used, leaving 6 bits for hosts.

2^6 = 64 total IP addresses per subnet.

## Step 4: Calculate Usable Hosts per Subnet

In every subnet, you cannot use the very first address (Network ID) or the very last address (Broadcast ID). You must always subtract 2.

$64 - 2 = 62$ usable hosts per subnet.

## Step 5: Find the "Magic Number" (Block Size)

The magic number tells you how your networks increment.

256 - 192 = {64} (Notice this matches your total host count!).