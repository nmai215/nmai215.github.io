---
layout: default
permalink: /projects/
---
{% include nav.html %}

## Projects & Hands-On Experience

### CyberOps Projects
#### [Mini SOC](/assets/docs/Mini%20SOC.pdf){:target="_blank"}
- **Description:** Built a small-scale Security Operations Center (SOC) lab by installing Sysmon on a Windows virtual machine and forwarding its logs to Splunk for centralized monitoring and analysis.
- **Tools / Platforms:** Sysmon, Splunk, Windows 11
- **What I Learned:** I learned how Sysmon records detailed security events such as process creation, network connections, and file changes, and how to use Splunk as a SIEM to search those logs and spot suspicious activity. This project gave me hands-on experience with the same monitoring and investigation workflow used by SOC analysts.
  
#### [Threat Hunting: Splunk](/assets/docs/Threat%20Hunting.pdf){:target="_blank"}
- **Description:** Practiced threat hunting by generating system activity on a Windows 11 machine, such as making failed login attempts and running PowerShell activity, and then using Splunk to search and analyze the resulting Sysmon logs.
- **Tools / Platforms:** Sysmon, Splunk, Windows 11
- **What I Learned:** I learned how to proactively hunt for threats instead of waiting for alerts, and what types of activity can indicate an attack, such as suspicious process creation and password spraying. I also learned how to write Splunk searches to find these patterns in large volumes of log data.
  
#### [Wireshark Essentials](/assets/docs/Wireshark%20essentials.pdf){:target="_blank"}
- **Description:** Captured and analyzed live network traffic in Wireshark, applying display filters and inspecting individual packets to understand how data moves across a network.
- **Tools / Platforms:** Wireshark, Windows 11
- **What I Learned:** I learned how to filter traffic by protocol, IP address, and port, how to follow TCP streams to reconstruct conversations, and how protocols like TCP and HTTP appear at the packet level. I also learned how analysts use packet captures to investigate suspicious activity and confirm whether an attack occurred.
  
#### [Wireshark Attack: PCAP Analysis](/assets/docs/Wireshark%20attack.pdf){:target="_blank"}
- **Description:** Analyzed network traffic captures from simulated attacks to identify suspicious behavior and determine what type of attack occurred.
- **Tools / Platforms:** Wireshark, Windows 11
- **What I Learned:** I learned how to recognize attack patterns in network traffic and identify two types of attacks: a port scan, revealed by a single host sending connection requests to many ports in a short time, and a brute-force attack, revealed by repeated login attempts against HTTP from the same source. This showed me how analysts use packet captures to confirm and classify attacks during an investigation.
  
#### [Vulnerability Scanning: Nessus](/assets/docs/Vulnerability%20scanning.pdf){:target="_blank"}
- **Description:** Ran a vulnerability scan on my own Windows 11 system using Nessus, then reviewed and prioritized the findings by severity.
- **Tools / Platforms:** Nessus, Windows 11
- **What I Learned:** I learned how to read a Nessus report, where findings are ranked by severity (Critical, High, Medium, Low, and Info), and how to interpret issues, such as an untrusted SSL certificate. I also learned why vulnerability scanning is a proactive security control: even when few vulnerabilities are found, it identifies weaknesses before an attacker can exploit them. Scan results also help security teams make risk-based decisions by separating real risks from background noise.
  
#### [Windows System Hardening](/assets/docs/System%20hardening.pdf){:target="_blank"}
- **Description:** Hardened a Windows 11 system by enabling security controls that reduce risk, including potentially unwanted app (PUA) protection, tamper protection, automatic screen lock, and Windows Defender Firewall.
- **Tools / Platforms:** Windows 11, Windows Security, Windows Defender Firewall
- **What I Learned:** I learned how each control reduces the system's attack surface: PUA protection blocks unwanted software, tamper protection stops malware from disabling security settings, automatic screen lock prevents unauthorized physical access, and the firewall filters unwanted network traffic. I also learned that threats are always present even when no attack is visible, so layering multiple protections (defense in depth) is essential to keeping a system secure.

### NDG Guided Labs
#### [Lab Name]
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**

### XP Cyber Challenges
#### [Interns & HR on the Domain Controller](/assets/docs/XP%201.pdf){:target="_blank"}
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**
  
#### [Helpdesk Fun: User Workstation Nightmares](/assets/docs/XP%202.pdf){:target="_blank"}
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**
  
#### [Dangerous Drives](/assets/docs/XP%203.pdf){:target="_blank"}
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**
  
#### [Preventative Protection: Thwarting the Imminent Threat](/assets/docs/XP%204.pdf){:target="_blank"}
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**

### NCL Cyberskyline
#### NCL Fall 2026
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**

### Cybersecurity Workforce Simulations
#### [GRC Risk Decision](/assets/docs/GRC%20Risk%20Decision.pdf){:target="_blank"}
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**
  
#### [Vulnerability Prioritization](/assets/docs/Vulnerability%20Prioritization.pdf){:target="_blank"}
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**
  
#### [Cybersecurity Crisis Decision Room](/assets/docs/Cybersecurity%20Crisis%20Decision%20Room.pdf){:target="_blank"}
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**
  
#### [Help Desk Role Simulation](/assets/docs/Help%20Desk%20Role%20Simulation.html){:target="_blank"}
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**
  
#### [SOC Tier 1 Role Simulation](/assets/docs/SOC%20Tier%201%20Simulation.html){:target="_blank"}
- **Description:**
- **Tools / Platforms:**
- **What I Learned:**
  
#### Building This Portfolio
- **Description:** Designed and built this portfolio website from scratch using GitHub Pages, organizing my work into separate pages with a shared navigation bar.
- **Tools / Platforms:** GitHub, GitHub Pages, Jekyll, Markdown, HTML
- **What I Learned:** I learned the basics of HTML and Markdown, including how to structure pages, add images, and create links. I also learned how websites locate files, which helped me troubleshoot broken links caused by relative file paths, spaces in file names, and case-sensitive names. Along the way, I applied security thinking to web development: adding `rel="noopener noreferrer"` to links that open in new tabs to prevent tabnabbing. Understanding HTML also helps me in cybersecurity, since reading a page's code is key to analyzing phishing sites and understanding web attacks like cross-site scripting (XSS).
