# SWYNEX-task2-network-security-analysis
Network traffic analysis using Wireshark in a controlled Kali Linux environment. Identifying DNS, TCP, ICMP, HTTP traffic and potential security concerns.

Tools Used

- Kali Linux
- Wireshark

Project Objectives

- Capture network traffic.
- Identify network protocols.
- Analyze DNS, TCP, ICMP and HTTP traffic.
- Investigate potentially suspicious patterns.
- Document security observations.

Methodology

1. Started Wireshark on the eth0 interface.
2. Generated test traffic using ping, nslookup and curl.
3. Captured and saved network traffic.
4. Applied Wireshark display filters.
5. Analyzed DNS, TCP, ICMP, SYN, HTTP and retransmission traffic.

Results

Test| Observation
DNS| Packets detected
TCP| Packets detected
ICMP| Packets detected
SYN| No packets in latest reported result; verification required
HTTP| Packets detected
TCP retransmission| None detected

Security Recommendations

- Prefer HTTPS for secure communication.
- Monitor unusual DNS requests.
- Investigate unexpected connection attempts.
- Regularly monitor network traffic.

Conclusion

This project provided practical experience in network traffic capture, protocol identification and defensive security analysis using Wireshark.

Disclaimer

All testing was performed using authorized lab traffic in a controlled environment.
