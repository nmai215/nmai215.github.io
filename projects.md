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
![Splunk search results showing Sysmon events](/assets/images/splunk%20ss.png)
  
#### [Wireshark Essentials](/assets/docs/Wireshark%20essentials.pdf){:target="_blank"}
- **Description:** Captured and analyzed live network traffic in Wireshark, applying display filters and inspecting individual packets to understand how data moves across a network.
- **Tools / Platforms:** Wireshark, Windows 11
- **What I Learned:** I learned how to filter traffic by protocol, IP address, and port, how to follow TCP streams to reconstruct conversations, and how protocols like TCP and HTTP appear at the packet level. I also learned how analysts use packet captures to investigate suspicious activity and confirm whether an attack occurred.
  
#### [Wireshark Attack: PCAP Analysis](/assets/docs/Wireshark%20attack.pdf){:target="_blank"}
- **Description:** Analyzed network traffic captures from simulated attacks to identify suspicious behavior and determine what type of attack occurred.
- **Tools / Platforms:** Wireshark, Windows 11
- **What I Learned:** I learned how to recognize attack patterns in network traffic and identify two types of attacks: a port scan, revealed by a single host sending connection requests to many ports in a short time, and a brute-force attack, revealed by repeated login attempts against HTTP from the same source. This showed me how analysts use packet captures to confirm and classify attacks during an investigation.
![Filtered results in Wireshark](/assets/images/wireshark.png)
  
#### [Vulnerability Scanning: Nessus](/assets/docs/Vulnerability%20scanning.pdf){:target="_blank"}
- **Description:** Ran a vulnerability scan on my own Windows 11 system using Nessus, then reviewed and prioritized the findings by severity.
- **Tools / Platforms:** Nessus, Windows 11
- **What I Learned:** I learned how to read a Nessus report, where findings are ranked by severity (Critical, High, Medium, Low, and Info), and how to interpret issues, such as an untrusted SSL certificate. I also learned why vulnerability scanning is a proactive security control: even when few vulnerabilities are found, it identifies weaknesses before an attacker can exploit them. Scan results also help security teams make risk-based decisions by separating real risks from background noise.
![Nessus Scan Results](/assets/images/nessus%20scan.png)

#### [Windows System Hardening](/assets/docs/System%20hardening.pdf){:target="_blank"}
- **Description:** Hardened a Windows 11 system by enabling security controls that reduce risk, including potentially unwanted app (PUA) protection, tamper protection, automatic screen lock, and Windows Defender Firewall.
- **Tools / Platforms:** Windows 11, Windows Security, Windows Defender Firewall
- **What I Learned:** I learned how each control reduces the system's attack surface: PUA protection blocks unwanted software, tamper protection stops malware from disabling security settings, automatic screen lock prevents unauthorized physical access, and the firewall filters unwanted network traffic. I also learned that threats are always present even when no attack is visible, so layering multiple protections (defense in depth) is essential to keeping a system secure.

#### [Authentication and Password Security](/assets/docs/Password%20security.pdf){:target="_blank"}
- **Description:** Used Python to explore how passwords are stored and attacked. I ran a script (`hash_maker.py`) that converts passwords into SHA-256 hashes, then ran a dictionary attack script (`crack_demo.py`) that hashes common passwords and compares them to the stored hash to look for a match. When the hashing script failed with an indentation error, I found and fixed the problem in the Python code before continuing.
- **Tools / Platforms:** Python, `hashlib` (SHA-256), Windows Command Prompt, Windows 11
- **What I Learned:** I learned why systems store password hashes instead of plain-text passwords: hashing is one-way, so a stolen hash can't simply be reversed. I also learned how attackers get around this with dictionary and brute-force attacks, which hash huge numbers of guesses until one matches. Weak and common passwords fall quickly this way, while the long passphrase I tested wasn't found in the dictionary at all. This showed me why strong password policies and multi-factor authentication matter: even if an attacker guesses or cracks a password, MFA adds another barrier between them and the account.
![Password hashing in Command Prompt](/assets/images/password%20hashing.png)

### XP Cyber Challenges
#### [Interns & HR on the Domain Controller](/assets/docs/XP%201.pdf){:target="_blank"}
- **Description:** Secured a company's file shares so that only authorized employees could access sensitive HR and Accounting data. In Active Directory, I disabled a user account, created security groups (HRSec, AccountingSec, and Miscellaneous), assigned users to them, and restricted two users so they could only log on to a specific workstation. On a Linux file server, I configured Samba shares and file system permissions so that each share was limited to its department's security group and Domain Admins, with access explicitly denied to everyone else.
- **Tools / Platforms:** Active Directory Users and Computers, Windows Server (Domain Controller), Linux
- **What I Learned:** I learned how to apply the principle of least privilege by giving users only the access their roles require, and why managing permissions through security groups is more scalable and less error-prone than assigning them to individual users. I also learned how Windows and Linux systems work together in a domain environment, and how to layer security by restricting access at both the Samba share level and the Linux file system level. This lab also reinforced good habits like backing up configuration files before making changes and disabling accounts that should no longer have access, such as a former employee's account.
  
#### [Helpdesk Fun: User Workstation Nightmares](/assets/docs/XP%202.pdf){:target="_blank"}
- **Description:** Resolved several issues on a user's Windows workstation while logged in as that user, Sergio Chanel. I restored swapped mouse buttons and hidden desktop icons, fixed a lost internet connection by disabling an incorrect proxy server setting, and mapped the HR network share to drive H. Before mapping the drive, I used the `net use` command to check for and remove existing connections that could conflict with the new mapping.
- **Tools / Platforms:** Windows 10 Settings, File Explorer, Command Prompt
- **What I Learned:** I learned how to diagnose and fix common end-user issues methodically, the kind of tickets help desk and IT support staff handle every day. I also learned how to manage network drive connections from both the command line and the graphical interface. The proxy issue showed me a security connection as well: unexpected proxy settings can be a sign of malware or an attacker trying to intercept web traffic, so knowing where to check them is useful beyond basic troubleshooting.
  
#### [Dangerous Drives](/assets/docs/XP%203.pdf){:target="_blank"}
- **Description:** Cleaned an infected USB drive on a sheep-dip workstation, an isolated computer used to safely scan removable media. After enabling hidden items in File Explorer, I found that the antivirus had been set up with scan exclusions, removed them, and scanned the drive with ClamWin. I deleted each infected file individually so the legitimate HR files stored alongside them stayed intact, then re-scanned to confirm the drive was clean. I also found a hidden virus disguised as a fake "Microsoft Security Essence" shortcut, traced its target to a malicious batch file hidden in `C:\Windows\System32`, and removed both the malware's folder and the shortcut.
- **Tools / Platforms:** ClamWin Antivirus, Windows File Explorer, Windows (sheep-dip workstation)
- **What I Learned:** I learned how to remove malware while preserving data integrity, since deleting an entire infected folder would have destroyed legitimate business files. I also learned common tricks attackers use to avoid detection: hiding files, adding antivirus exclusions so their files aren't scanned, and disguising malware with names that look like real security software. This lab showed me why it's important to verify the results with a second scan, and why organizations use isolated sheep-dip machines to inspect USB drives before they reach the main network.
  
#### [Preventative Protection: Thwarting the Imminent Threat](/assets/docs/XP%204.pdf){:target="_blank"}
- **Description:** Protected a Windows domain controller from an active EternalBlue attack. Using PowerShell as an administrator, I checked whether the vulnerable SMBv1 protocol was enabled with `Get-SmbServerConfiguration`, disabled it with `Set-SmbServerConfiguration`, and ran the check again to confirm the change. This stopped the attack without blocking port 445, which the network still needed for normal file sharing over newer SMB versions.
- **Tools / Platforms:** PowerShell, Windows Server (Domain Controller)
- **What I Learned:** I learned how EternalBlue exploits a flaw in the outdated SMBv1 protocol, and why disabling vulnerable legacy protocols is an effective way to reduce a system's attack surface. I also learned to weigh security against availability: blocking port 445 entirely would have stopped the attack but also broken file sharing, while disabling only SMBv1 removed the risk and kept the network working. Finally, the lab reinforced the habit of verifying every change instead of assuming it worked.

#### [Secure Domain Accounts & Passwords? Probably Worth](/assets/docs/XP%205.pdf){:target="_blank"}
- **Description:** Created a Group Policy Object (GPO), then linked and enforced it at the domain level so its settings applied to every account in the domain. Following the organization's security policy, I configured password requirements (minimum and maximum password age, minimum length, password history, and complexity), disabled storing passwords with reversible encryption, and set account lockout rules (lockout threshold, lockout duration, and the reset counter).
- **Tools / Platforms:** Group Policy Management Console (GPMC), Group Policy Management Editor, Windows Server (Domain Controller)
- **What I Learned:** I learned how organizations enforce security policies across every account at once through Group Policy, instead of configuring each user or computer by hand. I also learned what each setting protects against: complexity, length, and password history make passwords harder to guess or reuse, lockout rules stop brute-force attacks by blocking repeated login attempts, and disabling reversible encryption keeps passwords from being stored in a form that is easy to recover.

#### [Strengthening System Security](/assets/docs/XP%206.pdf){:target="_blank"}
- **Description:** Secured remote access to a production web server and a backup server. From a Linux machine and a Windows machine, I generated RSA key pairs and installed the public keys on the production server so administrators could log in with SSH keys instead of passwords. On the backup server, I installed and configured OTPW (One-Time Passwords) by generating a one-time password list, integrating OTPW into SSH's login process through PAM, updating the SSH server configuration, and testing that each password worked only once.
- **Tools / Platforms:** SSH, `ssh-keygen`, `ssh-copy-id`, OTPW, PAM, Linux (Bash), Windows PowerShell, `nano`
- **What I Learned:** I learned how public key authentication works: the private key stays on the user's machine while the public key is placed on the server, so no password is ever sent over the network and brute-force attacks become ineffective. I also learned how OTPW combines a memorized prefix password with a single-use password from a printed list, so a stolen or intercepted password can't be reused. Configuring SSH from both Linux and Windows showed me how to manage secure access across different operating systems. Finally, I learned that some lab settings, like keys without a passphrase and allowing direct root login, would be tightened in a real environment, where I would protect keys with a passphrase and require administrators to log in with their own accounts instead of root.

### [NCL Cyberskyline](/assets/docs/ncl-certificates.pdf){:target="_blank"}
#### NCL Fall 2026 - Individual and Team Games
- **Description:** Competed in the National Cyber League (NCL) Fall 2026 season, a national cybersecurity competition with 6,530 players from more than 600 schools. In the Individual Game, I placed 941st out of 5,961 students (85th percentile) with 87.5% accuracy, well above the 74.8% average, and earned 6 CompTIA Continuing Education Units. In the Team Game, my team placed 190th out of 3,034 teams (94th percentile), including 10th place nationally in Network Traffic Analysis with 100% accuracy.
- **Tools / Platforms:** Cyber Skyline, Wireshark, John the Ripper, Hashcat, YARA, Python, Linux command line
- **What I Learned:** I learned to apply my skills under time pressure across nine categories, from analyzing packet captures and log files to cracking password hashes, decoding encrypted messages, and recovering digital evidence. Network Traffic Analysis was my strongest category in both games, which reflects the packet analysis skills I built in my Wireshark labs. The Team Game taught me how to divide challenges based on each member's strengths and work through difficult problems together. The competition also showed me where to keep improving, especially web application exploitation and advanced scanning and reconnaissance.

### Cybersecurity Workforce Simulations
#### [GRC Risk Decision](/assets/docs/GRC%20Risk%20Decision.pdf){:target="_blank"}
- **Description:** Led a team advising a fictional organization that depended on an older, unsupported system it could not afford to replace immediately. We analyzed the risk's likelihood and impact, weighed the business constraints, and recommended mitigating the risk by isolating the system, restricting access to authorized users, monitoring it, and planning a budget and timeline for replacement.
- **Tools / Platforms:** Claude
- **What I Learned:** I learned the four risk treatment options (mitigate, accept, avoid, and transfer) and that the most secure option isn't always the right business decision. Replacing the system would have reduced risk but caused major cost and disruption, so mitigation with a replacement plan was the more defensible choice. I also learned that some risk always remains, and management needs to understand and own it.
  
#### [Vulnerability Prioritization](/assets/docs/Vulnerability%20Prioritization.pdf){:target="_blank"}
- **Description:** Led a team in an AI-driven simulation where a fictional hospital had six vulnerabilities but resources to fix only three that week. Our final Top 3 were an internet-facing patient portal vulnerability (CVSS 9.8, no web application firewall), a VPN flaw actively exploited by ransomware groups (CVSS 7.5), and a SQL injection in an API connected to databases containing payment card numbers and Social Security numbers. We deferred a 9.1-rated imaging server vulnerability because its fix required an eight-hour shutdown that would have disrupted emergency trauma care, and planned compensating controls until the next maintenance window.
- **Tools / Platforms:** Claude, CVSS
- **What I Learned:** I learned that vulnerability management means more than sorting by CVSS score. Active exploitation, internet exposure, sensitive data, and business impact can make a lower-scored vulnerability more urgent than a higher one. As team lead, I learned to keep the group focused, make sure everyone was heard, and adjust our ranking when new evidence appeared.
  
#### [Cybersecurity Crisis Decision Room](/assets/docs/Cybersecurity%20Crisis%20Decision%20Room.pdf){:target="_blank"}
- **Description:** Served as Crisis Team Lead in a 10-round AI-driven simulation of a ransomware incident with possible data exfiltration, picking up after the SOC had escalated it. Our cross-functional team prioritized containment, scoping, and recovery; decided which critical service to restore first when resources were limited; refused to reconnect a partially affected system despite business pressure; and prepared an executive briefing for management.
- **Tools / Platforms:** Claude
- **What I Learned:** I learned how to make decisions with incomplete information by separating confirmed facts from assumptions, and why recovery must use verified clean backups even if that means more data loss or downtime. When new evidence showed compromised accounts, our team revised an earlier decision, which taught me that changing course based on evidence is a strength. I also learned how to communicate honestly with executives and customers without promising restoration times or making unsupported claims about data exposure.
  
#### [Help Desk Role Simulation]
- **Description:** Worked as an IT Help Desk analyst on a team in a simulated ServiceNow ticketing environment, handling 20 end-user tickets. Personally resolved or escalated tickets including a computer failing to boot (diagnosed as a RAM/POST failure from the beep pattern), a CEO gift card phishing email, a malicious USB drive, suspected ransomware, suspected unauthorized remote access, a locked payroll account, a request for admin credentials, and a request for a former employee's password.
- **Tools / Platforms:** ServiceNow (simulator)
- **What I Learned:** I learned how to document tickets clearly with work notes and resolution notes, assign priority based on impact and urgency, and recognize when a "help desk" issue is really a security incident that needs to be escalated to the SOC. I also learned to hold security boundaries under pressure, such as refusing to share passwords or admin credentials even when a user had an urgent deadline, and to verify a user's identity before resetting an account.
  
#### [SOC Tier 1 Role Simulation]
- **Description:** Worked on a team as SOC Tier 1 analysts triaging 20 simulated security alerts from SIEM, EDR, firewall, DLP, and cloud logs. Alerts included impossible travel logins, encoded PowerShell commands, data exfiltration, Mimikatz credential dumping, command-and-control beaconing, privilege escalation to Domain Admins, SQL injection attempts, ransomware precursors, malicious inbox forwarding rules, and a publicly exposed AWS S3 bucket.
- **Tools / Platforms:** ServiceNow (simulator), SIEM, EDR, and cloud alert data
- **What I Learned:** I learned the Tier 1 triage process: reviewing an alert, identifying what to investigate (source IPs, user accounts, process trees, authentication history), recommending containment, and deciding when to escalate to Tier 2 or Incident Response. I also learned to recognize common attacker techniques and to document findings without claiming more than the evidence supports.
  
#### Building This Portfolio
- **Description:** Designed and built this portfolio website from scratch using GitHub Pages, organizing my work into separate pages with a shared navigation bar.
- **Tools / Platforms:** GitHub, GitHub Pages, Jekyll, Markdown, HTML
- **What I Learned:** I learned the basics of HTML and Markdown, including how to structure pages, add images, and create links. I also learned how websites locate files, which helped me troubleshoot broken links caused by relative file paths, spaces in file names, and case-sensitive names. Along the way, I applied security thinking to web development: adding `rel="noopener noreferrer"` to links that open in new tabs to prevent tabnabbing. Understanding HTML also helps me in cybersecurity, since reading a page's code is key to analyzing phishing sites and understanding web attacks like cross-site scripting (XSS).
