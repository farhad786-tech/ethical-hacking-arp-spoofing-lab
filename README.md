# ARP Spoofing Lab

In this lab, I studied how ARP works in a local network and how attackers can use it for a Man-in-the-Middle (MITM) attack. I used Kali Linux and Scapy to poison the ARP tables of two virtual machines, then checked the results and analyzed ARP traffic with Wireshark. I also checked the management service on a pfSense firewall.

I did this lab for my Ethical Hacking class (CSCY 3800) in September 2026.

## What I Used

- Kali Linux
- Scapy (Python)
- Ubuntu
- Wireshark
- pfSense

## My Lab Setup

All machines were on a private host-only network (`192.168.56.0/24`) in VirtualBox.

| Machine | Role | IP address | MAC address |
|---|---|---|---|
| Client-A | Target | 192.168.56.101 | 08:00:27:e2:b4:cf |
| Kali Linux | Attacker | 192.168.56.102 | 08:00:27:5a:87:bc |
| Server-A | Target | 192.168.56.104 | 08:00:27:01:d4:a5 |
| pfSense | Firewall | 192.168.56.100 | — |

**Client-A network settings**
![Client-A IP and MAC address](01-client-a-ip.jpg)

**Server-A network settings**
![Server-A IP and MAC address](02-server-a-ip.png)

## What I Did

1. I checked the normal ARP tables on Client-A and Server-A with `arp -a`.
2. I turned on IP forwarding in Kali Linux so the connection kept working while traffic passed through it.
3. I used a Scapy script to send fake ARP replies to Client-A and Server-A.
4. I checked both ARP tables again to see what changed.
5. I used Wireshark with the `arp` filter to look at the spoofing traffic.
6. I checked that the pfSense web management service was running.

## The Attack

ARP does not check who sends a reply. My Scapy script sent each target a fake reply so that each one linked the other's IP address to Kali Linux's MAC address.

**The Scapy script**
![Scapy ARP spoofing script](05-scapy-script.jpg)

**The script running**
![Scapy script sending ARP replies](10-scapy-running.jpg)

## Before and After

Kali Linux's MAC address was `08:00:27:5a:87:bc`. After the attack, both targets had that MAC address saved for the other machine, which means the attack worked and Kali Linux was in the middle.

### Client-A

Its entry for Server-A (192.168.56.104) changed from the real MAC address to Kali Linux's.

**Before**
![Client-A ARP table before the attack](03-client-a-arp-before.jpg)

**After**
![Client-A ARP table after the attack](06-client-a-arp-after.jpg)

### Server-A

Its entry for Client-A (192.168.56.101) changed from `08:00:27:e2:b4:cf` to Kali Linux's MAC address.

**Before**
![Server-A ARP table before the attack](04-server-a-arp-before.png)

**After**
![Server-A ARP table after the attack](07-server-a-arp-after.jpg)

## pfSense Check

I confirmed the pfSense web management service (nginx) was running and listening on TCP port 80.

**pfSense console**
![pfSense console menu](09-pfsense-console.jpg)

**Service check**
![pfSense nginx listening on port 80](08-pfsense-nginx.jpg)

## How to Protect Against It

I did not test these in the lab, but they are common ways to detect or stop ARP spoofing:

- Look for one MAC address that is using more than one IP address
- Use a tool like arpwatch to watch for ARP changes
- Turn on Dynamic ARP Inspection on managed switches
- Use HTTPS and SSH so the data is encrypted, even if it is intercepted

## What I Learned

I learned how ARP works and why it is easy to abuse: it trusts any reply it receives. Seeing the same attacker MAC address appear on both machines made the attack clear. I also got more comfortable with Wireshark, Kali Linux, Scapy and the Linux command line, and I can now recognize suspicious ARP activity.

## Note

I did this on isolated lab virtual machines for learning. Do not try this on a network without permission.

**Farhad Batori**
