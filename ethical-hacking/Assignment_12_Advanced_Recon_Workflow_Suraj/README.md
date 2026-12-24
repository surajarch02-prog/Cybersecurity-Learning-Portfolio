# Assignment 12 - Advanced Recon Workflow

Name: Suraj
Date: 2026-12-24

## Task 1 - Certificate Transparency (crt.sh)

- Target query: `%tesla.com`
- crt.sh returned "502 Bad Gateway" on every attempt, so the actual
  results screenshot could not be captured.
- `screenshots/task1_crtsh_502_error.jpg` shows this error.
- Status: pending — mentor has been asked whether a retry or an
  alternate Certificate Transparency source (e.g. Cert Spotter) is
  acceptable.

## Task 2 - Amass Passive Enumeration

- Command: `amass enum -passive -d yahoo.com`
- Findings retrieved and exported with `amass subs -names -d yahoo.com`.
- `screenshots/task2_amass_yahoo.jpg` shows the discovered names:
  yahoo.com plus 19 subdomains (20 entries total).
