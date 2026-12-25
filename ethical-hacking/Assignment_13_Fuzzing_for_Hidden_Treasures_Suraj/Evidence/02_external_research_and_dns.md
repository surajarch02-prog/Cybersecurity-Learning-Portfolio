# Assignment 13 — External Research and DNS Investigation

Investigation date: 2026-12-24

## 1. Authorized Target Scope

Selected approach: Option A — Original assignment target.

Target:
http://testphp.vulnweb.com/

Resolved IPv4 recorded:
44.228.249.3

No alternate target was substituted.

## 2. External Availability Research

External monitoring research was reviewed to understand whether the
target might have experienced availability problems.

Recorded findings:
- An IsItDownOrJustMe monitoring result reported a timeout from a
  San Francisco monitoring point. Its displayed last recorded check
  was 2026-12-21 12:14:43 UTC.
- User-submitted reports were found from multiple countries and dates.
  These reports are not controlled measurements.
- A Secably report described a completed external scan on
  2026-12-09, with six findings and a crawler result of one page.
- ScamAdviser crawler metadata displayed HTTP status 200, but crawler
  metadata may be stale or cached and is not proof of live availability.

These sources provided mixed historical observations. They do not
establish a current global outage or prove that the target is
permanently unavailable.

## 3. Hosting and Infrastructure Context

Research associated 44.228.249.3 with:
- ASN: AS16509.
- Network operator: Amazon.com, Inc.
- Prefix: 44.224.0.0/11.
- Reverse hostname recorded:
  ec2-44-228-249-3.us-west-2.compute.amazonaws.com

This is infrastructure attribution, not evidence of access to the
target's AWS account or configuration.

No AWS security group, network ACL, route table, instance firewall,
or server-side configuration was inspected.

## 4. Official Target Reference

The Acunetix documentation identifies
http://testphp.vulnweb.com as an Acunetix evaluation target.

Historical crawler documentation listed example paths and files.
Those historical references are not current live responses and are
not claimed as findings from this investigation.

## 5. R2 — Independent ISP Comparison

The intended comparison was between two independent Internet providers.

Mobile data and Wi-Fi were tested. However, the available evidence
does not establish that both paths were independent upstream ISPs.
The user did not have a second SIM or independent ISP available for
a controlled third-network comparison.

Therefore:
- Two access-network environments were tested.
- A genuinely independent ISP comparison remains incomplete.
- This limitation must not be hidden.

## 6. R3 — DNS Infrastructure Investigation

DNS-over-HTTPS tests were conducted using Google and Cloudflare.

A record:
- Google DoH returned 44.228.249.3.
- Cloudflare DoH returned 44.228.249.3.

AAAA:
- No AAAA answer was returned by either tested resolver.

CNAME:
- No CNAME answer was returned by either tested resolver.

NS records for vulnweb.com:
- ns-1450.awsdns-53.org
- ns-136.awsdns-17.com
- ns-1588.awsdns-06.co.uk
- ns-557.awsdns-05.net

SOA:
- Primary: ns-136.awsdns-17.com
- Responsible party: awsdns-hostmaster.amazon.com
- Serial: 1
- Refresh: 7200
- Retry: 900
- Expire: 1209600
- Minimum: 86400

Resolver TTL values differed. This is compatible with resolver caching
and observation timing and is not, by itself, evidence of DNS
inconsistency.

A random test hostname:
r3-check-20261224-1820.vulnweb.com

Google DoH returned status 3 (NXDOMAIN) for that random label.
This single result does not prove the absence of every possible
wildcard DNS configuration.

Direct-IP HTTP connection to 44.228.249.3:80 timed out.
Hostname HTTP connection to testphp.vulnweb.com, resolving to the
same IP, also timed out.

Interpretation:
The two tested DoH resolvers returned a consistent A record.
The direct-IP timeout makes DNS resolution an unlikely primary
explanation for the observed TCP connection failure.

## 7. DNS Evidence Limitation

The system getent utility was not installed in the relevant Termux
investigation. The DNS resolution evidence described here comes from
the DoH tests, not from getent.

DNSSEC status is not asserted from the resolver AD flag alone.

## 8. Overall Research Conclusion

External research was mixed and included historical or user-submitted
observations. Local DNS resolution was consistent across the two
tested DoH providers.

The investigation did not establish whether the target-side service,
intermediate network path, or a filtering mechanism caused the
connection timeouts.

Root cause remains UNRESOLVED.
