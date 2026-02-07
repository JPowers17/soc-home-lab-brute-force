## Phase 1: Virtual Machine Setup

**1. Create Ubuntu Server VM**
 - Type: Linux
 - Version: Ubuntu (64-bit)
 - RAM: 4 GB
 - CPU: 2 cores
 - Disk: 20 GB

Skip Unattended Guest OS Install and Guest Additions to maintain full visibility into user creation, authentication behavior, and logging.

Remove the Ubuntu ISO from the virtual optical drive to prevent accidental reinstallation.

## Phase 2: Linux Configuration

**1. Update System**
 - sudo apt update && sudo apt upgrade -y

**2. Install OpenSSH Server**
 - sudo apt install openssh-server -y
 - sudo systemctl enable ssh
 - sudo systemctl start ssh

**3. Verify SSH**
 - systemctl status ssh

## Phase 3: Splunk Enterprise Setup (Windows)

**1. Install Splunk Enterprise**
 - Download Splunk Enterprise (Free)
 - Default port: 8000

**2. Enable Receiving**
 - Settings → Forwarding and Receiving
 - Configure Receiving
 - Add new receiving port: 9997

**3. Verify Firewall**
 - Allow inbound TCP traffic on port 9997

## Phase 4: Universal Forwarder Setup (Ubuntu)

**1. Install Splunk Universal Forwarder**
 - sudo tar -xvzf splunkforwarder-*.tgz -C /opt
 - sudo /opt/splunkforwarder/bin/splunk start --accept-license

Create Splunk admin username/password when prompted

**2. Configure Forwarding Destination**
 - sudo /opt/splunkforwarder/bin/splunk add forward-server <Windows_IP>:9997 -auth <admin_user>:<admin_pass>

Verify:
 - sudo /opt/splunkforwarder/bin/splunk list forward-server

Expected:
 - Active forwards:
   - <Windows_IP>:9997

**3. Monitor Authentication Logs**
 - sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log \
   - sourcetype linux_secure \
   - index main \
   - auth <admin_user>:<admin_pass>
 - sudo /opt/splunkforwarder/bin/splunk restart

Verify monitoring:
 - sudo /opt/splunkforwarder/bin/splunk list monitor

## Phase 5: Simulate Attack Activity

**1. Generate Failed SSH Logins**

From Windows:

 - ssh -p 2222 wronguser@<VM_IP>
 - Wrong password

Repeat multiple times to simulate brute-force attempts

## Phase 6: Detection & Analysis in Splunk

In Search & Reporting:

 - Basic Search
   - index=* sourcetype=linux_secure
 - Failed Login Detection
   - index=* "Failed password"