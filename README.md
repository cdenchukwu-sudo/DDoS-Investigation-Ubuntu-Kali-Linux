# Investigation of DDoS Attacks on Ubuntu Using Kali Linux

**Level 3 Cyber Security | Portfolio project**

## Project overview
This educational project investigates denial-of-service (DoS) and distributed denial-of-service (DDoS) behaviour, network visibility, server resource monitoring and protective controls in an authorised virtual laboratory. A DDoS incident involves multiple traffic sources; the two-machine laboratory alone does not demonstrate a distributed attack. The approach uses normal diagnostic traffic and approved offline incident captures, not disruptive live traffic.

## Objectives
- Configure and document Kali Linux and Ubuntu in Oracle VirtualBox.
- Establish a normal network baseline and analyse packets with Wireshark.
- Inspect Ubuntu system performance, firewall rules and logs.
- Evaluate defensive controls and document findings using GitHub.

## Practical evidence and command lines

### 1. Oracle VirtualBox laboratory
<img width="957" height="610" alt="image" src="https://github.com/user-attachments/assets/2ac943b3-857f-4f18-906b-a51f804a96a6" />
Kali Linux acts as the investigation workstation and Ubuntu acts as the laboratory server. Verify that the virtual adapters use the authorised isolated network before testing. The supplied terminal screenshots demonstrate that both guests are running; they do not establish adapter mode or isolation.



### 2. Kali Linux network configuration
```bash
ip addr show
cat /etc/os-release
```
**Screenshot summary:** The supplied Kali terminal screenshot shows two active Ethernet interfaces and a secondary private IPv4 address. Operating system release information is a separate pending evidence item.

### 3. Ubuntu network configuration
```bash
hostnamectl
ip addr show
free -h
```
**Screenshot summary:** The supplied Ubuntu screenshot shows two active Ethernet interfaces. The secondary interface is on the same private subnet as Kali. Memory and hostname results require additional evidence.

### 4. Connectivity baseline
<img width="960" height="469" alt="image" src="https://github.com/user-attachments/assets/0ee3ad29-e5c1-45de-a380-9622e7454f85" />

```bash
ping -c 4 <authorised-private-Ubuntu-IP>
```
After verifying isolation, send four ordinary diagnostic requests. Record packet loss and round-trip time. **Evidence pending.**

### 5. Wireshark packet capture and analysis
<img width="1225" height="682" alt="image" src="https://github.com/user-attachments/assets/21da7092-1ae5-444d-837a-d74586b523ed" />

```bash
wireshark
```
Select the verified laboratory adapter, capture the four diagnostic requests and replies, stop the capture and apply the display filter `icmp`. Examine source, destination, protocol, packet length and timestamp. **Genuine Wireshark screenshot pending**; no packet counts or test results have been claimed.

### 6. Recorded incident analysis
<img width="800" height="553" alt="image" src="https://github.com/user-attachments/assets/9cd7eba4-43b7-4197-90f7-a4b844e67614" />

```bash
wireshark -r approved-capture.pcapng
```
Use a tutor-approved offline capture. Inspect Protocol Hierarchy, Conversations and I/O Graphs, comparing traffic patterns with the baseline. Do not replay recorded traffic. A traffic increase alone does not prove malicious intent. **Evidence pending.**

### 7. Ubuntu resource monitoring
<img width="836" height="529" alt="image" src="https://github.com/user-attachments/assets/65638ad5-13dd-4221-9fd7-dcbaca2ee339" />

```bash
top

free -h
uptime
ip -s link
```
Record CPU, available memory, system load and network counters. These show current system behaviour, not measurements from a historical attack. **Evidence pending.**

### 8. Firewall and system logs
<img width="836" height="425" alt="image" src="https://github.com/user-attachments/assets/dd56687a-a225-4dae-805d-20e1c76325cc" />

```bash
sudo ufw status verbose
journalctl -p warning -n 30 --no-pager
```
Review the firewall and warnings. Host-based filtering is useful but cannot independently prevent upstream bandwidth saturation. **Evidence pending.**

## Testing and evaluation

| Test | Status |
| --- | --- |
| Kali network interfaces | Confirmed by supplied screenshot |
| Ubuntu network interfaces | Confirmed by supplied screenshot |
| Network isolation and connectivity | Pending |
| Wireshark baseline and incident analysis | Pending |
| CPU, memory and firewall checks | Pending |

## Risk management
Use only authorised systems, keep testing isolated, create snapshots and redact sensitive details before publishing evidence. Raw packet captures and unsanitised coursework should remain private. The UK Computer Misuse Act 1990 is relevant to unauthorised service disruption.

## Conclusion
The project demonstrates foundational Linux networking and cyber security investigation skills. The current evidence establishes network configuration, not a completed DDoS incident or measured mitigation effectiveness. Further genuine captures and repeatable measurements are needed.

## References
- [Kali Linux documentation](https://www.kali.org/docs/)
- [Ubuntu Server documentation](https://ubuntu.com/server/docs/)
- [Wireshark documentation](https://www.wireshark.org/docs/)
- [GitHub documentation](https://docs.github.com/)
- [Computer Misuse Act 1990](https://www.legislation.gov.uk/ukpga/1990/18/contents)
