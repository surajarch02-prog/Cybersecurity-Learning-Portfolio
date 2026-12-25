# Assignment 13: Fuzzing for Hidden Treasures

Name: Suraj
Date: 24 December 2026

## Status

| Task | Status |
|---|---|
| Directory fuzzing on testphp.vulnweb.com | Not completed (connection timed out) |
| Directory fuzzing practice on a local demo server | Completed |
| Subdomain fuzzing command and explanation | Documented, not run |

**Important:** the screenshot in this package is from a local demo server on my
own device. It is not a result from testphp.vulnweb.com.

## 1. Original target

Command required by the assignment:

    ffuf -w /usr/share/wordlists/dirb/common.txt -u http://testphp.vulnweb.com/FUZZ -mc 200,301

On my system the wordlist is at `/usr/share/dirb/wordlists/common.txt`.

The domain resolved to 44.228.249.3, but connections to it timed out on mobile
data and on Wi-Fi, while example.com worked. The cause is not known. This does
not prove that the site is down for everyone.

## 2. Local demo

Server (Python), with three test folders:

    mkdir -p ~/ffuf-lab/admin ~/ffuf-lab/images ~/ffuf-lab/uploads
    cd ~/ffuf-lab
    python3 -m http.server 8080 --bind 127.0.0.1

Scan:

    ffuf -w /usr/share/dirb/wordlists/common.txt -u http://127.0.0.1:8080/FUZZ -mc 200,301

Result:

| Path | Status |
|---|---|
| / (main page) | 200 |
| admin | 301 |
| images | 301 |
| uploads | 301 |

Here 301 means the folder exists and the server redirects to the same path with
a `/` at the end.

Screenshot: `Screenshots/01_ffuf_local_demo.jpg`

## 3. Subdomain fuzzing

    ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -u http://FUZZ.testphp.vulnweb.com/ -mc 200,301

`FUZZ` is replaced by each word in the list, for example `admin` becomes
`admin.testphp.vulnweb.com`. A response code alone does not prove that a
subdomain is real. Details: `Documentation/subdomain_fuzzing.txt`.

## Folders

- `Screenshots/`: local demo result
- `Logs/`: local demo terminal output
- `Documentation/`: subdomain notes and research sources
- `Evidence/`: tool checks and connectivity tests
