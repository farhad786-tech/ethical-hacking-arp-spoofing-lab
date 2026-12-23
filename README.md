# ARP Spoofing Lab

In this lab, I studied how ARP works in a local network and how attackers can use it for a Man-in-the-Middle (MITM) attack. I used Kali Linux and Scapy to poison the ARP tables of two virtual machines, then used Wireshark to analyze ARP spoofing traffic.

I did this lab for my Ethical Hacking class (CSCY 3800) in September 2026.

## What I Used

- Kali Linux
- Scapy (Python)
- Ubuntu
- Wireshark
- pfSense

## My Lab Setup

| Machine | Role | IP address |
|---|---|---|
| Client-A | Target | 192.168.56.101 |
| Kali Linux | Attacker | 192.168.56.102 |
| Server-A | Target | 192.168.56.104 |
| pfSense | Firewall | 192.168.56.100 |

## What I Did

1. I checked the normal ARP table on Client-A with `arp -a` and wrote it down.
2. I turned on IP forwarding in Kali Linux so it could pass packets between the two machines.
3. I used Scapy to send fake ARP replies to Client-A and Server-A.
4. I checked the ARP tables again to see what changed.
5. I opened an ARP spoofing capture in Wireshark and used the `arp` filter to find the attacker and the victim.
6. I checked that the pfSense web management service was running with `sockstat -4 -l | grep nginx`.

## What I Found

Kali Linux's MAC address was `08:00:27:5a:87:bc`.

**Client-A's entry for Server-A (192.168.56.104)**

- Before the attack: `08:00:27:01:d4:a5`
- After the attack: `08:00:27:5a:87:bc`

**Server-A's entry for Client-A (192.168.56.101)**

- After the attack: `08:00:27:5a:87:bc`

Both machines had Kali Linux's MAC address saved for the other machine, so the attack worked. Kali Linux was now in the middle.

On pfSense, the web management service was running on TCP port 80.

## Screenshots

**Client-A before the attack**
![Client-A ARP table before the attack](screenshots/arp-before.png)

**Client-A after the attack**
![Client-A ARP table after the attack](screenshots/arp-after-client.png)

**Server-A after the attack**
![Server-A ARP table after the attack](screenshots/arp-after-server.png)

**pfSense service check**
![pfSense service check](screenshots/pfsense-service.png)

## How to Protect Against It

I did not test these in the lab, but they are common ways to detect or stop ARP spoofing:

- Look for one MAC address that is using more than one IP address
- Use a tool like arpwatch to watch for ARP changes
- Turn on Dynamic ARP Inspection on managed switches
- Use HTTPS and SSH so the data is encrypted

## What I Learned

I learned how ARP works and why it is easy to abuse: it does not check who sends a reply. I also got more comfortable with Wireshark, Kali Linux and the Linux command line, and I can now recognize suspicious ARP activity.

## Note

I did this on lab virtual machines for learning. Do not try this on a network without permission.

**Farhad Batori**
