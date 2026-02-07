## Issue: Forwarder Inactive
- Cause: Incorrect Windows IP
- Fix: nc -vz <Windows_IP> 9997
- Re-added forward-server with correct IP

## Issue: Logs Not Appearing in Splunk
- Cause 1: A shared folder between the host machine and the VM did not support live log updates
- Fix: Deployed the Splunk Universal Forwarder directly on the Ubuntu VM and forwarded logs over the network
- Cause 2: Sourcetype mismatch (auth.log vs linux_secure)
- Fix: Explicitly set sourcetype in forwarder:
  - -sourcetype linux_secure

## Issue: SSH Connection Timeout
- Cause: NAT networking blocked inbound access
- Fix: Set up port forwarding in VirtualBox
- Instructions, if needed:
  - VirtualBox → Settings → Network → Adapter 1 (NAT) → Click Advanced → Port Forwarding → Add New Rule
  - Name: SSH
  - Protocol: TCP
  - Host Port: 2222
  - Guest Port: 22
  - From Windows Terminal: ssh -p 2222 yourusername@localhost