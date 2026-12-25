# Assignment 13 — External Research Source Register

Research reference date: 2026-12-24
Target: http://testphp.vulnweb.com/

## 1. External Availability Monitoring

IsItDownOrJustMe:
https://isitdownorjustme.net/status/testphp-vulnweb-com/

Recorded observation:
The page displayed a timeout from digitalocean-sfo2, with last
observed timestamp 2026-12-21 12:14:43 UTC.

Limitation:
A single monitoring location does not establish global outage.
User-submitted reports are not controlled measurements.

## 2. External Scanner Research

Secably:
https://www.secably.com/benchmarks/

Recorded observation:
The page described scans conducted between December 8 and 12, 2026.
It reported six findings for testphp.vulnweb.com in its December 9
scan and stated that its crawler reached one page.

Limitation:
This is a third-party scanner's report, not our ffuf result.
It does not prove current reachability from our network.

## 3. Official Evaluation Target Reference

Acunetix / Invicti evaluation registration documentation:
https://www.acunetix.com/support/docs/faqs/registration-evaluation/

Recorded observation:
The documentation lists http://testphp.vulnweb.com among its
evaluation sites.

Limitation:
This establishes the documented evaluation-target reference,
not current availability or authorization for activities outside
the published testing scope.

Additional historical manual reference:
https://www.acunetix.com/resources/wvs11manual.pdf#page=18

## 4. Historical Website Metadata

ScamAdviser:
https://www.scamadviser.com/check-website/testphp.vulnweb.com

Recorded observation:
The page displayed website metadata including IP and HTTP status.

Limitation:
The page itself indicated that its website scan data was not recent.
It must not be treated as a live connectivity measurement.

## 5. IP and Hosting Context

IPaddress.com:
https://www.ipaddress.com/website/testphp.vulnweb.com/

Recorded observation:
The page displayed the target IPv4 address 44.228.249.3 and
historical website metadata.

Limitation:
Third-party IP and geolocation information can be approximate
or change over time. It does not expose the target owner's
cloud configuration.

## 6. Evidence Classification

These URLs are external research references, not raw terminal logs.

External reports are contextual evidence only. Local DNS, routing,
curl, and Python socket results are documented separately in:

- Evidence/02_external_research_and_dns.md
- Evidence/03_network_connectivity_investigation.md

No external source is used to claim that the target was globally
down or that a specific firewall caused the connection failures.
