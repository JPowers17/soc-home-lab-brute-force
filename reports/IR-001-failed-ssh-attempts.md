## Multiple Failed SSH Login Attempts

### Information:

- **Incident Type:** Brute Force Attempts
- **System Affected:** Ubuntu SSH Server
- **Category:** Authentication Abuse
- **Log Source:** auth.log
- **Detection Method:** Splunk SIEM Log Monitoring
- **Severity:** Low

### Description:

Multiple failed SSH authentication attempts were detected against an Ubuntu server. Attempts originated from the host system via NAT port forwarding during a simulated attack exercise.

### Findings:
- Repeated failed login attempts
- Same source IP
- Nonexistent usernames and wrong passwords

### Action Taken:
- Identified suspicious IP
- Confirmed brute force behavior
- No successful login detected

### Recommendation:
- Enable SSH key authentication
- Disable root login
- Implement fail2ban