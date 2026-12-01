# Self-contained-SOC-Command-Dashboard
Command dashboard to master Tier-1 incident triage
# From 109 Scattered Bookmarks to a Tier-1 SOC Command Center: How I Built My Cybersecurity Training Dashboard

*Transparency Note: Every tool, triage workflow, and detection framework featured in this project was compiled through independent cybersecurity research, official documentation, and hands-on walkthroughs from the cybersecurity YouTube community.*

---

If you are training to become a **Security Operations Center (SOC) Analyst**, you know the "bookmark trap" all too well.

One week you are watching a YouTube breakdown of a phishing campaign and bookmark **PhishTool** and **dmarcian**. The next week you are studying malware sandboxes and save **ANY.RUN**, **Joe Sandbox**, and **VirusTotal**. Before long, your browser bar is overflowing with over a hundred unorganized links—and when you sit down to work through a simulated alert, you waste precious minutes digging through folders trying to remember which tool checks passive DNS versus which one parses SMTP headers.

To solve that problem, I took my entire raw Netscape bookmarks export (`SOC TOOLS-Bookmarks.html`—109 raw links across 10 categories) and engineered it into an interactive **SOC Analyst Training & Triage Command Center**.

Here is what I learned along the way, how independent research and YouTube shaped the architecture, and how you can structure your own Tier-1 SOC study workflow.

---

## 1. Where the Data Came From: Research + YouTube Blue Team Labs

Building a reliable SOC toolkit isn't about collecting the flashiest links; it is about understanding **when** and **why** a Tier-1 analyst pivots from one data point to the next. My curation process relied on two primary pillars:

### A. Hands-On YouTube Walkthroughs
Much of my practical understanding of alert triage came from watching seasoned incident responders and DFIR practitioners walk through real attacks on YouTube:
* **13Cubed:** Taught me how to look beneath the surface of Windows event logs, process creation chains, and memory artifacts rather than blindly trusting an antivirus verdict.
* **John Hammond:** Demonstrated how everyday utilities like **GCHQ CyberChef** and **RegExr** turn obfuscated Base64 PowerShell scripts and malicious macros into readable indicators of compromise (IOCs).
* **MyDFIR:** Bridged the gap between theory and Tier-1 reality—showing how to structure a phishing investigation from email header extraction all the way to sandbox detonation and containment.
* **Professor Messer & NetworkChuck:** Reinforced the foundational networking, DNS, subnetting, and Linux CLI skills required to read firewall logs and packet captures with confidence.

### B. Open-Source Cybersecurity Research & Frameworks
To ensure the dashboard aligned with industry standards rather than ad-hoc guessing, I mapped the tools against established defensive frameworks:
* **MITRE ATT&CK® & ATT&CK Navigator:** Every alert tells a story. Mapping indicators to specific Tactics and Techniques (like `T1566` Spearphishing or `T1071` Application Layer Protocol C2) helps analysts anticipate what an attacker will try next.
* **Lockheed Martin Cyber Kill Chain®:** Useful for identifying whether an intrusion was blocked at *Delivery* or progressed to *Command and Control*.
* **The DFIR Report & Malware-Traffic-Analysis.net:** Studying real intrusion case studies and raw `.pcap` captures revealed which tools practitioners actually reach for under pressure—such as **GreyNoise** (to filter out harmless internet scanner noise), **crt.sh** (to spot newly registered lookalike TLS certificates), and **GTFOBins / HijackLibs** (to catch living-off-the-land binary abuse).

---

## 2. Turning Static Bookmarks into an Active Triage Workflow

A list of links is passive. A SOC analyst's mindset has to be **procedural**. When designing the dashboard, I organized the deduplicated tools into 10 operational categories—**Threat Intel, Malware, IP Reputation, Website Analysis, Online Sandbox, Resources, Phishing, Cyber Tools, Cyber News, and General/OS**—and built three interactive **Tier-1 Incident Drill Scenarios** directly on top of them:

1. **Drill 01: Suspicious Phishing Email with Attachment**
   * *Phase 1 (Header & Auth):* Trace SMTP hops and SPF/DKIM/DMARC alignment using **Google Admin Toolbox Messageheader**, **Azure MHA**, and **dmarcian**.
   * *Phase 2 (URL & Domain Recon):* Extract links with **ConvertCSV**, check domain age via **DomainTools Whois**, and safely render landing pages in **urlscan.io**.
   * *Phase 3 (Attachment Detonation):* Inspect `.eml` structure in **PhishTool** and detonate payloads inside **ANY.RUN** or **Hybrid Analysis**.
   * *Phase 4 (CTI & Containment):* Pivot on hashes in **VirusTotal** and **AlienVault OTX**, then execute the **Counteractive IR Phishing Playbook**.

2. **Drill 02: Outbound C2 Beaconing Alert from Endpoint**
   * Filter benign scanner traffic with **GreyNoise** and **Cisco Talos**, inspect passive DNS and certificate transparency logs via **ThreatMiner** and **crt.sh**, verify process hashes in **ThreatFox**, and map adversary behavior in **MITRE ATT&CK**.

3. **Drill 03: Compromised Web Server / Suspicious Binary**
   * Validate public exploits via **NVD** and **Exploit-DB**, check Unix binary abuse on **GTFOBins**, decode web-shell payloads in **CyberChef**, and hunt for detection logic in **SigmaHQ**.

---

## 3. Key Takeaways for Aspiring SOC Analysts

If you are building your own home lab or preparing for your first Tier-1 SOC interview, keep these three lessons in mind:

* **Context Beats Reputation Scores:** An IP address having a "clean" score doesn't make it safe if it was registered yesterday and is receiving periodic HTTPS beacons at 3:00 AM. Always pivot across at least two independent intelligence sources.
* **Never Detonate on Your Host:** Always use isolated environments—whether cloud sandboxes like **ANY.RUN**, disposable browsers like **Browserling / Kasm**, or local **REMnux** virtual machines.
* **Track Your Reps:** Watching a YouTube video feels productive, but muscle memory comes from doing the analysis yourself. That is why I built a local **"Mark Practiced"** progress tracker and **Analyst Triage Scratchpad** right into the dashboard.

---

*Have a favorite OSINT, PCAP, or DFIR tool that belongs in a Tier-1 SOC playbook? Drop it in the comments—continuous research is what keeps blue teams ahead.*
