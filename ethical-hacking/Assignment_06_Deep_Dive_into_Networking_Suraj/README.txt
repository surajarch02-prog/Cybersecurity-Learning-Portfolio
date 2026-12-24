ASSIGNMENT 6 - DEEP DIVE INTO NETWORKING

Environment:
Android 12, Termux, Kali NetHunter, PCAPdroid.

TASK 1 - NETWORK COMMANDS

Commands executed:
- arp -a
- netstat -ano

Results:
- ARP table access was denied by Android (/proc/net/arp).
- netstat -ano completed, but no Internet ESTABLISHED connection
  was exposed to Termux.
- Application/PID identification could not be completed.

Evidence:
- task1_arp_final_attempt.txt
- task1_netstat_final_attempt.txt
- task1_screenshot.jpg

TASK 2 - PACKET CAPTURE AND ANALYSIS

Capture:
- Chrome traffic captured using PCAPdroid.
- Requested website: neverssl.com

Analysis:
- TShark 5.0.1
- Termshark 2.4.0
- Total packets: 920
- Frame 732: HTTP GET /online
- Frame 737: HTTP GET /online/
- Host: lushuniquefunkiss.neverssl.com
- Destination TCP port: 80

Evidence:
- assignment6_neverssl_capture.pcap
- task2_http_evidence.txt
- task2_screenshot.jpg

LIMITATIONS

1. Android restricted access to the ARP table.
2. Termux did not expose an Internet ESTABLISHED connection.
3. Packet analysis was performed using TShark and Termshark.
4. A live capture using the official Wireshark GUI was not verified.

All results and limitations are reported as observed.
No unavailable result is represented as successful.

END OF REPORT
