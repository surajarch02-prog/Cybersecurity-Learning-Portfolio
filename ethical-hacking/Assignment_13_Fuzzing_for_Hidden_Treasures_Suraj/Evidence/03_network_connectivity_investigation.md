# Assignment 13 — Network Connectivity Investigation

Investigation date: 2026-12-24

Target hostname:
testphp.vulnweb.com

Target IPv4:
44.228.249.3

Intended application protocol:
HTTP

## 1. Mobile Data Investigation

Recorded observations:
- General Internet access was available.
- Target DNS resolution succeeded.
- HTTP connection to target port 80 timed out.
- TCP port 80 connection attempt failed.
- Earlier route trace showed intermediate-hop responses but did not
  establish reachability to the target.
- The observed mobile route included a CGNAT-range address.

No conclusion is made that the target server was down.

## 2. Wi-Fi Investigation

Interface:
wlan0

Recorded local address:
10.61.205.36/24

Gateway:
10.61.205.207

Recorded observations:
- wlan0 was UP.
- General Internet test to example.com succeeded with HTTP/2 200.
- Target DNS resolved to 44.228.249.3.
- HTTP port 80 timed out.
- HTTPS port 443 timed out.
- TCP connection attempts to target ports 80 and 443 failed.
- Gateway ping succeeded: 4 packets received out of 4.
- Target ping received no replies in the recorded test.

ICMP silence is not proof that the target host is offline. ICMP may
be filtered or deprioritized.

## 3. Android Host and Kali Environment Comparison

Recorded observations:
- Android Termux and Kali reported the same network namespace:
  net:[4026531915].
- Android Termux UID: 10211.
- Kali UID: 100000.
- Both environments observed wlan0 at 10.61.205.36/24 and gateway
  10.61.205.207.
- Android route lookup for the target succeeded using policy table
  1033:
  44.228.249.3 via 10.61.205.207 dev wlan0
  src 10.61.205.36 uid 10211
- Kali did not display the same policy routing rules in its
  restricted view.

The Kali route-rule visibility difference is not proof that Android
and Kali use separate network namespaces or independent network paths.

## 4. R4 — TCP Baseline and Repeatability

Termux curl measurements:

Control — example.com HTTP:
- HTTP status: 200
- Connect time: 3.118865 seconds
- Total time: 3.210753 seconds
- Resolved IP: 104.20.23.154

Control — example.com HTTPS:
- HTTP status: 200
- Connect time: 0.040216 seconds
- Total time: 0.204417 seconds
- Resolved IP: 104.20.23.154

Target hostname HTTP:
- Three attempts.
- All returned HTTP 000.
- Connect time displayed as 0.000000.
- Total time approximately 8 seconds per attempt.
- Curl exit code 28.

Target direct IP HTTP with Host header:
- Two attempts.
- All returned HTTP 000.
- Connect time displayed as 0.000000.
- Total time approximately 8 seconds per attempt.
- Curl exit code 28.

Interpretation:
General outbound HTTP and HTTPS worked. Repeated target hostname and
direct-IP HTTP attempts timed out before a TCP connection was
established.

This supports a target-specific or destination-path-specific failure.
It does not identify the exact cause.

## 5. R5 — Network Path Isolation

Android route lookup:
44.228.249.3 via 10.61.205.207 dev wlan0 table 1033
src 10.61.205.36 uid 10211

Diagnostic tool discovery:
- traceroute: not available.
- tracepath: not available.
- mtr: not available.
- busybox: not available.

Therefore TCP traceroute to port 80 could not be performed.

ICMP test:
- 3 packets transmitted.
- 0 received.
- 100% packet loss.

This does not identify the hop where traffic may be blocked.

## 6. R5-B — Built-in Tool Discovery

Termux tools found:
- nc
- ncat
- netcat
- telnet
- python
- python3

Not available:
- openssl
- traceroute
- tracepath
- mtr
- busybox

No packages were installed and no permission changes were made
during this discovery step.

## 7. R5-C — Python Socket-Level TCP Test

Actual reported terminal results:

CONTROL_HTTP — example.com:80
RESULT: CONNECTED
ELAPSED: 0.195s

TARGET_HTTP_IP — 44.228.249.3:80
RESULT: FAILED
ERROR: TimeoutError: timed out
ELAPSED: 8.007s

TARGET_HTTPS_IP — 44.228.249.3:443
RESULT: FAILED
ERROR: TimeoutError: timed out
ELAPSED: 8.008s

Interpretation:
Python's standard socket API successfully connected to the control
host. It timed out when connecting directly to the target IP on both
ports 80 and 443.

This independently supports the earlier curl observations.
It does not prove whether the cause is target infrastructure,
intermediate routing, or traffic filtering.

## 8. Network Investigation Conclusion

Verified:
- Local target route lookup succeeded in Android.
- General Internet connectivity worked.
- DNS A record resolution worked.
- Target HTTP/TCP connection attempts repeatedly timed out.
- Python socket testing reproduced the target timeout.

Not verified:
- Successful TCP handshake with the target.
- Intermediate hop where traffic may be affected.
- Target-side firewall or cloud network configuration.
- Permanent or global target outage.
- Independent third-ISP comparison.

Final network investigation status:
PARTIAL — ROOT CAUSE UNRESOLVED.
