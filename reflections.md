---
layout: default
permalink: /reflections/
---
{% include nav.html %}

### Skills I Gained
Throughout my time in the Computer Systems Networking – Cybersecurity Specialization program at Houston City College, I've built a foundation that spans IT administration, networking, and security. In my coursework, I gained hands-on experience managing Microsoft Active Directory, deploying and managing virtual machines, and using PowerShell to configure and strengthen systems. On the security side, I learned to monitor systems with Sysmon and Splunk, hunt for threats in logs, analyze network traffic in Wireshark, harden Windows systems, and scan for vulnerabilities with Nessus. I also completed CISA's Industrial Control Systems cybersecurity training, which expanded my understanding to critical infrastructure. Just as important, I developed professional skills like documenting my work clearly, troubleshooting methodically, and researching problems independently until I found a solution. Building this portfolio also taught me the fundamentals of HTML and web publishing, and showed me how much security thinking applies even to a simple website.

### Challenges and How I Overcame Them
One of the biggest challenges I faced was during my threat hunting lab, when the activity I generated on my system wasn't showing up in Splunk. Since threat hunting depends entirely on having the right data, I couldn't move forward until I fixed the problem. I researched the issue and found two causes. First, Splunk needed the Sysmon add-on installed to properly read and interpret Sysmon's logs. Second, Windows wasn't recording failed logon attempts by default, so I used the `auditpol` command in the command prompt to enable auditing for failed logons.. Once both fixes were in place, my activity appeared in Splunk and I was able to complete the hunt. This taught me that a SIEM is only as useful as the data it receives, and that troubleshooting and research are just as important in cybersecurity as knowing how to use the tools.

### How My Understanding of Cybersecurity Has Grown
Before this course, I thought of cybersecurity mainly as stopping hackers when an attack happens. Now I understand that much of the work is proactive: monitoring logs, hunting for threats before alerts appear, scanning for vulnerabilities, and hardening systems to reduce the attack surface. I also learned that security is about prioritizing real risks rather than reacting to everything. My CISA ICS training showed me that cybersecurity protects critical infrastructure like water and power systems, not just computers and data.

### Areas I'm Still Improving
I'm continuing to build my skills in several areas. I want to become more comfortable writing Splunk searches (SPL) to investigate incidents more efficiently, and I plan to strengthen my scripting abilities by learning Python to automate security tasks. I'm also working toward earning my CompTIA Security+ certification to validate my knowledge as I prepare for a Tier 1 SOC analyst role. 
