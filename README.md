<div align="middle">
<img width="" height="240" alt="soc-analyst-from-scratch-banner (1)" src="https://github.com/user-attachments/assets/d0045156-748d-4741-8eec-2e34c0c2fc57" /></div>


<h3 align="left">SOC Analyst from Scratch</h3>

<img width="" height="323" alt="Screenshot 2026-07-19 201123" src="https://github.com/user-attachments/assets/df9387bc-8047-4032-955e-ebb1211b58dc" /><br>

<p align="left">A free, open curriculum for Security Operations Center analysts, built as a single self-contained reference site.</p>

<div align="left"> <h3>Description</h3></div>
 
This project is a free, open curriculum that documents everything a Security Operations Center analyst needs to know, organized the way real SOCs actually staff people rather than as a random list of topics. It is built as a single self-contained HTML site so it can be opened offline, forked, and run on your own machine without a build step or a server. The curriculum is designed for self-paced learning, portfolio building, and interview preparation, covering use cases such as:  

⦁ Tier 1 alert triage and escalation workflow  
⦁ Tier 2 investigation, incident response, and digital forensics  
⦁ Tier 3 threat hunting and detection engineering  
⦁ A career track covering homelabs, certifications, and interview prep  
 
*The project is lightweight and runs entirely in a browser with no dependencies beyond two Google Fonts, making it suitable for students, self-taught analysts, and working professionals who want a single reference they can keep coming back to.*

 
<div align="left"> <h3>Objectives</h3></div>
 
⦁ Structured **96 lessons** across three tiers and a career track, mapped to how SOCs actually promote analysts.  
⦁ Documented every lesson with a full explanation, a plain-language *why it matters* line, and a term-by-term breakdown.  
⦁ Built a working **Learn / Lab / Build** filter so lessons can be browsed by type instead of only by tier.  
⦁ Compiled a quick-reference **cheatsheet** covering Windows Event IDs, Linux log paths, common ports, SPL, Wireshark filters, MITRE ATT&CK tactics, and Sigma/YARA syntax.  
⦁ Authored **five incident response playbooks** for the scenarios that show up most often on a real SOC floor.  
⦁ Mapped a five-stage **roadmap** and a **certification order** alongside the curriculum, so the site doubles as a study plan.  
 
<div align="left"> <h3>Tools & Technologies</h3></div>
 

 
| Tool / Technology              | Purpose                                                                 |
| ------------------------------- | ------------------------------------------------------------------------ |
| **HTML5 / CSS3 / Vanilla JS**   | Single-file site, no build step, no framework dependency                 |
| **JetBrains Mono**               | Monospace typeface for labels, breakdown tables, and code references     |
| **Source Serif 4**               | Serif typeface for lesson content and long-form reading                  |
| **CSS Grid / Flexbox**           | Accordion layout for tiers, lessons, and playbooks                       |
| **SVG**                          | Curriculum-stack banner graphic, generated separately from the site      |
 
The curriculum content itself references the tools a working SOC actually uses day to day, including ***Splunk, Wazuh, Elastic/ELK, Microsoft Sentinel, CrowdStrike Falcon, Wireshark, Zeek, Suricata/Snort, Nessus, Qualys, MISP, TheHive/Cortex, VirusTotal, Volatility, Ghidra, Sigma, YARA, Atomic Red Team***, and ***the MITRE ATT&CK Navigator***.
 
<div align="left"> <h3>Site Structure</h3></div>
 
 
```bash
+----------------------------------------------------------+
|                        SOC Analyst                       |
|                       from Scratch                       |
+----------------------------------------------------------+
|  Hero  ->  Progress Strip  ->  Contents (Tier 1/2/3/     |
|                                Career, 96 lessons)       |
+----------------------------------------------------------+
|          Roadmap (5 stages, months 0 - 14+)              |
+----------------------------------------------------------+
|   Cheatsheet (Event IDs, ports, SPL, Wireshark, ATT&CK)  |
+----------------------------------------------------------+
|        Incident Response Playbooks (5, expandable)       |
+----------------------------------------------------------+
|  Tools Catalog  ->  Certification Roadmap  ->  Homelabs  |
+----------------------------------------------------------+
|                Colophon  ->  Footer                      |
+----------------------------------------------------------+
```
 
Every lesson row expands independently and every tier accordion tracks its own open state, so the DOM stays a flat, predictable structure instead of a nested single-page app.
 
<div align="left"> <h3>Curriculum Overview</h3></div>

 
⦁ **Tier 1 - Triage & Fundamentals** *(32 lessons)*  
Networking Fundamentals, Operating System Internals, Security Fundamentals, Intro to SIEM & Log Analysis, Alert Triage Workflow, Phishing & Email Analysis, Malware Concepts.
 
⦁ **Tier 2 - Investigation & Response** *(33 lessons)*  
SIEM Deep Dive, Network Security Monitoring, Endpoint Detection & Response, Threat Intelligence, Incident Response, Digital Forensics, Vulnerability & Cloud Monitoring, Applied Malware Analysis.
 
⦁ **Tier 3 - Threat Hunting & Detection Engineering** *(23 lessons)*  
Threat Hunting, Detection Engineering, Adversary Emulation & Purple Teaming, Advanced Malware & Reverse Engineering, SOAR & Automation, Governance, Metrics & Maturity.
 
⦁ **Career - Homelabs, Certifications & Getting Hired** *(8 lessons)*  
Portfolio & Job Search: homelab design, documentation, publishing detections, reading job postings, resume writing, mock interviews, and choosing between MSSP and in-house paths.
 
Each lesson is tagged **`Learn`, `Lab`, or `Build`** and opens into three parts: the explanation, a *why it matters* callout, and a breakdown table of every specific term the lesson names.
 
<div align="left"> <h3>Roadmap</h3></div>
 
⦁ **Months 0-3:** Foundations - work through Tier 1, begin studying for Security+, stand up a basic Wazuh instance.  
⦁ **Months 3-6:** First Tier 1 reps - apply for Tier 1 roles while starting Tier 2, publish the first homelab write-up.  
⦁ **Months 6-9:** Investigation depth - finish Tier 2, pass CySA+ or SC-200, close a full incident end to end.  
⦁ **Months 9-14:** Hunting & detection engineering - work through Tier 3, pass GCIH, publish real Sigma/YARA rules.  
⦁ **Months 14+:** Specialize & grow - pick forensics, threat intel, or governance as a specialty and move into Tier 2/3.  


> [!NOTE]
> The roadmap is a self-paced guide, not a fixed schedule.
> Adjust the timeline to the hours you actually have available - the order of tiers matters more than the calendar.


<div align="left"> <h3>Cheatsheet</h3></div>
 
 
Nine quick-reference cards covering the things an analyst looks up constantly during the first few months on shift:  

⦁ Windows Event IDs *(Security and Sysmon)*  
⦁ Linux log locations and journalctl commands  
⦁ Common ports  
⦁ Splunk SPL starter commands  
⦁ Wireshark filters  
⦁ MITRE ATT&CK tactics, in kill-chain order  
⦁ Sigma rule skeleton  
⦁ YARA rule skeleton  
 
<div align="left"> <h3>Incident Response Playbooks</h3></div>
 
Five scenarios, each expandable into a five-to-seven step walkthrough from detection through documentation:  
⦁ Phishing Email Reported  
⦁ Ransomware / Mass Encryption  
⦁ Brute Force / Credential Compromise  
⦁ Malware Detected on an Endpoint  
⦁ Unusual Outbound Data Transfer  


> [!TIP]
> These are starting templates. Thresholds, tool names, and escalation paths should be adapted to whatever SIEM, EDR, and ticketing stack your own environment actually runs.


<div align="left"> <h3>Running Locally</h3></div>

⦁ Clone the repository :  
 
```bash
git clone https://github.com/swastiksagar/socanalystfromscratch.git
```
 
⦁ Open the site directly in a browser :  
 
```bash
cd socanalystfromscratch
open soc-v5.html
```
 
No server, build step, or package installation is required. The two Google Fonts (**JetBrains Mono**, **Source Serif 4**) load over the network on first open; without a connection, the site falls back to system monospace and serif fonts.
 
