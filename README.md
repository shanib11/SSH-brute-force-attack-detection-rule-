# SSH-brute-force-attack-detection-rule-
This splunk rule detects possible SSH brute-force attacks by searching the last 10 minutes of `linux_secure` logs for lines containing “Failed password”, extracting the source IP, counting how many failed login attempts came from each IP, and alerting when any IP has more than 5 failures
