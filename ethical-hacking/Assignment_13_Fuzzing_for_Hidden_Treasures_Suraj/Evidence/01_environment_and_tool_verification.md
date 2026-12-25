# Assignment 13 — Environment and Tool Verification

Date of recorded investigation: 2026-12-24

## 1. Environment

- Environment: Kali NetHunter running inside Android/Termux.
- Distribution: Kali GNU/Linux Rolling.
- Kali version recorded: 2026.4.
- Kali username: kali.
- Workspace: /home/kali/Assignment13_Workspace/Assignment13_YourName.

Android-side diagnostics were also executed from Termux. Results from
Termux and Kali are not assumed to represent identical command
availability or privilege levels.

## 2. Fuzzing Tool

- Tool: ffuf.
- Version recorded: 2.3.0.
- Executable path: /usr/bin/ffuf.

The tool was identified and its version verified. This does not mean
that a successful directory or subdomain fuzzing run was completed.

## 3. Directory Wordlist

Assignment-prescribed path:

/usr/share/wordlists/dirb/common.txt

Verified local path:

/usr/share/dirb/wordlists/common.txt

Recorded verification:
- Size: 35,849 bytes.
- Entries: 4,614 lines.
- Permissions: 0644.
- SHA-256:
  d5f83f783b538d7c09ba57d165ab9cccc34f5be3c6f79cde0d77c608499f7026

The prescribed path and verified local path differ. The local path
was used in the previously attempted directory fuzzing command.

## 4. Subdomain Wordlist

Path:

/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

Recorded verification:
- Package: SecLists 2026.2-0kali1.
- Entries: 5,000.
- Size: 30,075 bytes.
- Permissions: 0644.
- SHA-256:
  e331367c140298cb179114fdeefa78f58f696219f0dec017a28bb79487cfcf19

## 5. Other Utilities

Recorded Kali-side availability:
- zip: /usr/bin/zip, Info-ZIP 3.0.
- Screenshot utilities: import and identify.
- ffuf: /usr/bin/ffuf.

Recorded Termux-side availability during R5-B:
- nc
- ncat
- netcat
- telnet
- python
- python3

The following tools were not available in the Termux R5-B check:
- openssl
- traceroute
- tracepath
- mtr
- busybox

The R5-B output did not list useful commands from toybox.

Tool availability is environment-specific. Termux availability must not
be represented as Kali-side availability.

## 6. Directory Fuzzing Command

Assignment-prescribed command:

ffuf -w /usr/share/wordlists/dirb/common.txt \
-u http://testphp.vulnweb.com/FUZZ \
-mc 200,301

Previously attempted local-path form:

ffuf \
-w /usr/share/dirb/wordlists/common.txt \
-u http://testphp.vulnweb.com/FUZZ \
-mc 200,301 \
-t 10 \
-rate 5

The attempted run encountered repeated connection errors and did not
establish successful findings. No valid directory finding is claimed.

## 7. Subdomain Fuzzing Command

ffuf \
-w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
-u http://FUZZ.testphp.vulnweb.com/ \
-mc 200,301 \
-t 10 \
-rate 5

This command is documented but was NOT RUN.

## 8. Verification Boundary

Tool and wordlist verification establishes that the required local
resources were identified. It does not establish successful fuzzing,
target reachability, or assignment completion.
