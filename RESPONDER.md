# Hack The Box — [RESPONDER]

- Platform: Hack The Box
- Lab Type: Starting Point
- Operating System: Linux
- Difficulty: [Very Easy]
- Date Completed: [05/21/26]
- Author: [Teal (Dalton Wright)]

## Objective

The objective of this lab is to explore vulnerabilites with the redis service

## Skills Demonstrated

- Network Enumeration
- Redis connection and navigation

## Lab Information

| Category | Details |
|---|---|
| Target IP | [10.129.1.209] |
| Machine Name | [Responder] |
| OS | [Linux] |
| Difficulty | [Very Easy] |
| Tools Used | Nmap |

## Enumeration

### Nmap Scan

- After several failed attempts to reach the target port, I decided to increase my range in sections. Doing this lowered the time it took to find the target port. Otherwise, trying to scan all ports from 1-7000 would have taken more than an hour, though in a true production environment, may be the case. 
- On Hack the Box's website I had a clue that the port would be a higher number, so I knew I had to look further than the standard 1000 ports on a regular Nmap scan.
- I decided to use the "--stats-every 30s" switch in case the scan took longer than expected and I could refine my search more, as I did with my earlier failed scans.

Command Used:

nmap -p6000-6999 10.129.1.209 --stats-every 30s

![RESPONDER_Nmap](Screenshots/RESPONDER_Nmap.png)



### Initial Access

- Initial access acheived by connecting to the redis server on the target host

![RESPONDER_Initial_Access](Screenshots/RESPONDER_Initial_Access.png)

---

# Flags Captured

![RESPONDER_Flag](Screenshots/RESPONDER_Flag.png)

## Lessons Learned

- The lessons learned for this lab are from a red team perspective and mostly have to do with the lesson from the HTB challenge.
- Services running on high number ports can take a long time to find if your search is not refined.
- Scanning in blocks of 1000 ports is faster than doing a larger block, e.g. scanning for port 1-7000.
- Fast scanning (using the -F flag) can also shorten time spent scanning by bypassing the need to complete the TCP handshake.
- Other methods such as the -T5 switch can be used, but it is more aggressive and can cause network congestion and trigger firewalls
