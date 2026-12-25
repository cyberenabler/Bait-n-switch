# Bait-n-switch
یہ دونوں پہلو ملا کر ایک مکمل ریڈمی بناتے ہیں، جس میں آپ کا پورٹ فولیو بھی چمکے گا اور دوسرے سیکھنے والوں کے لیے ایک عملی رہنمائی بھی ہوگی۔
Bait 'n' Switch: Azure Honeypot & SOC Analytics
Overview (Recruiter Focus)
A purposefully vulnerable Windows honeypot deployed in Azure to capture real-world internet telemetry. Acting as a SOC Analyst, I leveraged Microsoft Sentinel, KQL, and advanced digital forensics to analyze attacker techniques, log anomalies, and orchestrate security hardening.
Complete Workflow (Text-Based Mind Map)
[Internet / External Actors]
      │
      ▼ (Port 3389 - RDP Exposed)
[Bait VM (Windows Honeypot)]
      │
      │ (Microsoft Monitoring Agent - AMA)
      ▼
[Log Analytics Workspace]
      │
      ▼
[Microsoft Sentinel (SIEM)]
      │
      ├──► [KQL Detection Rules] ──► Brute Force Alerts
      │
      ├──► [Incident Triage]     ──► IP-to-Geo Mapping
      │
      └──► [Forensics / Analysis] ──► Event ID 4625 Parsing
      │
      ▼
[Hardening & Innovation]

Key Lab Phases
 * Deploying the Bait: Provisioning the VM, enabling RDP, and setting a strong password.
 * Telemetry Link: Connecting Windows Security Logs via AMA to Sentinel.
 * Detection Rule: Configuring KQL to trigger incidents on failed login attempts (Event ID 4625).
 * The Stakeout: Monitoring real-time authentication attempts and investigating incidents.
 * Hardening: Implementing continuous improvements to make the honeypot resilient.
Student Lab Practice Guide (Step-by-Step)
Objective
Set up your own mini-SOC and understand SOC fundamentals hands-on.
Step 1: Verification Check
Once deployed, confirm your VM is accessible via RDP.
 * Action: Check if your firewall / NSG rule is active.
Step 2: Testing Telemetry (KQL)
Open Sentinel -> Logs and execute this query to verify AMA is working:
SecurityEvent
| where EventID == 4625
| summarize AttemptCount = count() by IpAddress, TargetAccount
| top 10 by AttemptCount

 * What it shows: This query identifies failed login attempts (Brute Force). If you see results, your honeypot is successfully catching traffic.
Step 3: Incident Triage Practice
Investigate one of the flagged IPs from your KQL results.
 * Action 1: Map the IP to a location using a Geo-IP tool (e.g., VirusTotal).
 * Action 2: Check if the user account targeted exists in your VM.
Step 4: System Hardening (Bonus)
Now, think like a defender. How do you stop future attacks?
 * Apply MFA: Ensure all accounts require Multi-Factor Authentication.
 * Restrict Access: Modify the NSG to allow RDP only from your specific public IP.
 * Review Logs: Keep watching the failed login queries to see if brute force stops.
Final Deliverables (For Portfolio & Grading)
 * The Story: Clear documentation of deployment, attack detection, and forensic reconstruction.
 * The Artifacts: Screenshots from Sentinel showing incidents (include the KQL query result).
 * The Improvement: Documentation of hardening steps taken.
