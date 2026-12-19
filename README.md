[README.md](https://github.com/user-attachments/files/36594974/README.md)
# Nmap Port Scan Detection

## Objective
Run an Nmap SYN scan against a vulnerable machine and identify the scan in Wireshark, as a SOC analyst would.

## Lab setup
- Attacker: Kali Linux (192.168.247.131)
- Target: Metasploitable 2 (192.168.247.132)
- Hypervisor: VMware Workstation, NAT network
- Tools: Nmap, Wireshark

## Steps
1. Confirmed connectivity with `ping -c 4 192.168.247.132` (0% packet loss)
2. Started a Wireshark capture on eth0 with filter `ip.addr == 192.168.247.132`
3. Ran `sudo nmap -sS 192.168.247.132`
4. Stopped the capture and saved it as `nmap-syn-scan.pcapng`

## Findings
- Before the scan: 4 background packets (browser announcements, DHCP)
- During the scan: 2,245 packets captured, 2,029 matching the target filter
- Scan duration: ___ seconds
- Open ports found: ___ (matches Nmap output)

## How to detect a SYN scan
| Filter | What it shows |
|---|---|
| `tcp.flags.syn==1 && tcp.flags.ack==0` | SYN packets sent to many ports |
| `tcp.flags.reset==1` | RST replies from closed ports |
| `tcp.flags.syn==1 && tcp.flags.ack==1` | SYN-ACK replies from open ports |
| Statistics > Conversations > TCP | One source hitting hundreds of ports |

## Indicators of a port scan
- One source IP contacting many different destination ports
- Very short time window (a few seconds)
- Many RST replies from closed ports
- Half-open connections: SYN sent, then RST instead of completing the handshake

## Screenshots

### 1. Kali IP address
![ip a](01-kali-ip-a.png)

### 2. Target IP
![metasploitable ip](metaspolite-ip.png)

### 3. Ping test
![ping](03-ping-test.png)

### 4. Nmap SYN scan
![nmap](04-nmap-syn-scan.png)

### 5. Wireshark capture
![wireshark](05-wireshark-syn-scan.png)

### 6. SYN filter
![syn filter](06-syn-filter.png)

### 7. RST filter
![rst filter](07-rst-filter.png)

### 8. Open ports
![open ports](08-open-ports.png)

### 9. Conversations
![conversations](09-conversation.png)

## Conclusion

A SYN scan is easy to spot in packet captures: a single host probes many ports in seconds and the target answers with a burst of RST packets.
