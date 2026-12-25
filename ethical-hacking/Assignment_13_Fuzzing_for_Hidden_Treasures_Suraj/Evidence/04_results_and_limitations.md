# Results and Limitations

## Completed
- ffuf and wordlists checked.
- DNS and connectivity tests for the original target recorded.
- Directory fuzzing practised on a local server (127.0.0.1:8080):
  admin, images and uploads found with status 301.

## Not completed
- No directory finding on testphp.vulnweb.com.
- Subdomain fuzzing was documented but not run.

## Limitations
- The local demo does not replace the original target.
- The cause of the connection timeouts is not known.
- Evidence files are written summaries, not raw terminal logs.
