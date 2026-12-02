<p align="center">
  <img src="assets/header/coder-at-desk.gif" width="200" alt="" />
</p>

<h1 align="center">Jacob Cook</h1>

<p align="center"><b>Software Engineering · Security Automation · Internal Tools</b></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/jacobdcook/jacobdcook/main/assets/typing.svg" alt="Software for security and internal workflows; Python APIs, identity, and PostgreSQL-backed labs." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jcook-dev"><img src="https://img.shields.io/badge/LinkedIn-jcook--dev-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  &nbsp;
  <a href="https://jacobdcook.com"><img src="https://img.shields.io/badge/Portfolio-jacobdcook.com-4A90D9?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  &nbsp;
  <a href="https://www.jacobdcook.com/resume.pdf"><img src="https://img.shields.io/badge/Resume-Download_PDF-22C55E?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Security%2B-C8202F?style=for-the-badge&logo=comptia&logoColor=white" />
  <img src="https://img.shields.io/badge/CySA%2B-C8202F?style=for-the-badge&logo=comptia&logoColor=white" />
  <img src="https://img.shields.io/badge/PenTest%2B-C8202F?style=for-the-badge&logo=comptia&logoColor=white" />
  <img src="https://img.shields.io/badge/SecurityX-C8202F?style=for-the-badge&logo=comptia&logoColor=white" />
  <img src="https://img.shields.io/badge/CSIE-C8202F?style=for-the-badge&logo=comptia&logoColor=white" />
  <img src="https://img.shields.io/badge/CSAP-C8202F?style=for-the-badge&logo=comptia&logoColor=white" />
</p>

I build software for security and internal business workflows. My day job is **Service Desk Analyst at Williams-Sonoma**, supporting hardware, software, POS, and network issues across 600+ retail stores.

My personal projects cover Python APIs, identity detections, security automation, and desktop tools. Current lab work combines **PostgreSQL**, alert triage, and synthetic employee onboarding and rehire scenarios. These projects are separate from employer systems and use lab data.

**BS Computer Science, Sacramento State. MS Cybersecurity and Information Assurance, WGU, completed 2026.** Based in Sacramento and interested in software engineering for internal tools, backend development, security automation, and identity-focused roles.

## Start here: detection engineering

<p><a href="https://github.com/jacobdcook/wazuh-ransomware-early-warning"><img src="assets/trailcam/wazuh.webp" align="left" width="330" alt="Dusk trail-camera style image of a raccoon testing the latch of a closed cooler, for the Wazuh ransomware early-warning pack." /></a>
<a href="https://github.com/jacobdcook/wazuh-ransomware-early-warning"><b>Wazuh ransomware early-warning pack</b></a><br>
<i>Why a raccoon: it is caught testing the latch before the lid opens, the way these rules catch ransomware's first moves before anything is locked.</i><br>
ATT&amp;CK-mapped Wazuh and Sysmon rules that alert on ransomware's warning signs, like shadow-copy deletion, before the whole fleet is locked. 12 rules, 59 passing tests, synthetic lab data.<br>
<b>Harmless look-alike:</b> backup software that legitimately prunes shadow copies.<br clear="left" /></p>

<p><a href="https://github.com/jacobdcook/stryker-intune-detection-pack"><img src="assets/trailcam/stryker.webp" align="left" width="330" alt="Dusk trail-camera style image of a black bear sniffing the latched door of a steel food locker, for the Stryker / Intune detection pack." /></a>
<a href="https://github.com/jacobdcook/stryker-intune-detection-pack"><b>Stryker / Intune detection pack</b></a><br>
<i>Why a bear: it is caught at the locked food locker, the way these rules catch Intune admin access being abused to wipe devices.</i><br>
Detection-as-code for Intune admin abuse: 6 Sigma rules mapped to MITRE ATT&amp;CK, Sentinel KQL and response playbooks, modeled on the March 2026 Stryker attack.<br>
<b>Look-alike:</b> routine admin wipes. Checked against each admin's usual pattern, it caught 20 of 20 bad wipes and stayed quiet on 80 of 80 routine ones (lab, synthetic data).<br clear="left" /></p>

<p><a href="https://github.com/jacobdcook/ad-attack-lab"><img src="assets/trailcam/adlab.webp" align="left" width="330" alt="Dusk trail-camera style image of a coyote following a scent trail with its nose down, for the Active Directory attack lab." /></a>
<a href="https://github.com/jacobdcook/ad-attack-lab"><b>Active Directory attack lab</b></a><br>
<i>Why a coyote: it follows the scent trail one step at a time, the way an attacker follows a BloodHound path to domain admin. Each step has a detection.</i><br>
A deliberately vulnerable Active Directory domain I attack end to end (BloodHound, Kerberoasting, DCSync), with a detection for each step.<br>
<b>Look-alike:</b> real domain controllers copy the directory too, so the DCSync alert allowlists the lab's own DC.<br clear="left" /></p>

<sub>All three are home-lab projects on lab or synthetic data, separate from any employer systems.</sub>

## How I work

- **A detection without documented false positives is just future noise.** In the Intune pack's lab test, the plain wipe rule fired on all 100 synthetic events, routine wipes included; checking each admin's usual pattern is what cut it down to the real ones.
- **Keep changes in version control and check behavior with repeatable tests.** In lab testing, a PowerShell variant slipped past the ransomware pack's shadow-copy rule, so I added synthetic samples, widened the rule and wrote a regression test for it.
- **Automate repeated steps and make failures visible to the person responsible.** This page's Recently shipped list and stats card rebuild every day through a GitHub Actions workflow; if the main GitHub API calls fail, the stats script exits with an error, so the run fails visibly and the last good card stays up instead of an error card.

## Recently shipped

<!-- RECENT-WORK:START -->
- **[network-behavior-analyzer](https://github.com/jacobdcook/network-behavior-analyzer/commit/2387fa483069f4c1331bb0c917eb5047465974b3)** — Add Rejetto HFS CVE-2026-61500 forged-cookie and relay detections · *Dec 1, 2026*
- **[vuln-prioritizer](https://github.com/jacobdcook/vuln-prioritizer/commit/25a5f59b791b7cff462aa21e02a150aab5ea03b9)** — Show CISA required action and due date for KEV findings · *Nov 30, 2026*
- **[vuln-prioritizer](https://github.com/jacobdcook/vuln-prioritizer/commit/e4ffbc8150ab4d28938671c529e91d7856576c9b)** — Name the missing file or CSV column in error messages · *Nov 30, 2026*
- **[wazuh-ransomware-early-warning](https://github.com/jacobdcook/wazuh-ransomware-early-warning/commit/4d53acf24b9fa5fb39109481243d4a08fd69fd71)** — Map stock powershell group in test engine · *Nov 30, 2026*
- **[wazuh-ransomware-early-warning](https://github.com/jacobdcook/wazuh-ransomware-early-warning/commit/4f616feb35fe03be559b3766109816d50d6cbfc9)** — Chain rule 100122 from stock 91802; windows_powershell group does not exist in Wazuh 4.12 · *Nov 30, 2026*
<!-- RECENT-WORK:END -->

<sub>Auto-updated daily by [a GitHub Actions workflow](.github/workflows/update-stats.yml) — the same detection-as-code habit, applied to this page.</sub>

## Detection & response

- **[Blue Team SOC Monitoring Lab](https://github.com/jacobdcook/blue-team-soc-monitoring-lab)**<br>Wazuh SIEM in Docker: Linux log ingestion, brute-force detection, and documented alert triage with rule IDs.
- **[SOAR-lite IR Orchestrator](https://github.com/jacobdcook/soar-incident-orchestrator)**<br>Lightweight SOAR that ingests SIEM alerts and runs automated response playbooks for common threats.
- **[Network Behavior Analyzer](https://github.com/jacobdcook/network-behavior-analyzer)**<br>Detects C2 beaconing and data exfiltration from network behavior, with LLM-assisted summaries.
- **[Phishing Analysis Lab](https://github.com/jacobdcook/Phishing-Analysis-Lab)**<br>End-to-end phishing triage: header inspection, link extraction, VirusTotal enrichment, analyst reports.
- **[AI Log Auditor](https://github.com/jacobdcook/ai-log-auditor)**<br>Log-analysis pipeline with automated PDF reporting and LLM-assisted triage summaries.
- **[Vulnerability Prioritizer](https://github.com/jacobdcook/vuln-prioritizer)**<br>Ranks vulnerability findings by real-world risk: CISA KEV, EPSS and asset context, not CVSS alone.
- **[GPU Hash-Cracking Lab](https://github.com/jacobdcook/gpu-hash-cracking)**<br>Password cracking on an RTX 4090 with matching blue-team detections, synthetic data.
- **[Security+ Learning Lab](https://github.com/jacobdcook/security-plus-labs)** · **[TCM SOC 101 Notes](https://github.com/jacobdcook/tcm-soc-101-lab-notes)**<br>Hands-on labs and course notes.

## Identity & cloud

- **[Okta Detection Engine](https://github.com/jacobdcook/okta-detection-engine)**<br>Python detections for identity attacks: MFA fatigue, impossible travel, and more.
- **[AWS Identity Detection Lab](https://github.com/jacobdcook/aws-identity-detection-lab)**<br>Detection scenarios on synthetic AWS CloudTrail events, with pytest-backed detection logic.
- **[Cloud Security Auditor](https://github.com/jacobdcook/cloud-security-auditor)**<br>Finds risky settings in Terraform files (static analysis) and in live Azure resources, with suggested fixes.
- **[Azure Cloud Hardening Lab](https://github.com/jacobdcook/Azure-Cloud-Hardening-Lab)**<br>Hardened, secure Azure infrastructure deployed with Terraform.

## AI & desktop tools

- **[G3-GPT Document Retrieval](https://github.com/jacobdcook/G3-GPT)**<br>RAG platform with Azure SSO and role-based access control for enterprise document retrieval.
- **[Synapse AI Chat](https://github.com/jacobdcook/synapse)**<br>Multi-model desktop chat client for local Ollama models.
- **[Voxflow](https://github.com/jacobdcook/voxflow)**<br>Hold a key, speak, release: local, cross-platform, open-source push-to-talk dictation.
- **[Murmur](https://github.com/jacobdcook/murmur)**<br>Local streaming Kokoro text-to-speech for Claude Code (no cloud TTS), with music ducking, tray controls, hold-to-pause hotkeys and sentence-level playback.
- **[Whisper Transcribe](https://github.com/jacobdcook/whisper-transcribe)**<br>Local faster-whisper + CUDA transcription.
- **[Claude Code Skills](https://github.com/jacobdcook/claude-skills)**<br>Reusable Claude Code skill packs.

## Products (beta)

**[CareerHound](https://github.com/jacobdcook/careerhound-releases)**: desktop career workflow app with LinkedIn export import, draft review and a manual-send queue. Source is private during beta; public Windows, macOS and Linux builds live in [careerhound-releases](https://github.com/jacobdcook/careerhound-releases).

## Tech & tooling

**Languages & frameworks**

<p align="left">
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E" alt="JavaScript" />
  <img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React" />
  <img src="https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white" alt="C" />
</p>

**Security, cloud & infrastructure**

<p align="left">
  <img src="https://img.shields.io/badge/Sigma-Detections-1A73E8?style=for-the-badge" alt="Sigma" />
  <img src="https://img.shields.io/badge/MITRE-ATT%26CK-C0392B?style=for-the-badge" alt="MITRE ATT&CK" />
  <img src="https://img.shields.io/badge/Wazuh-SIEM-005792?style=for-the-badge&logo=wazuh&logoColor=white" alt="Wazuh" />
  <img src="https://img.shields.io/badge/Okta-identity-007DC1?style=for-the-badge&logo=okta&logoColor=white" alt="Okta" />
  <img src="https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure" />
  <img src="https://img.shields.io/badge/AWS-%23232F3E.svg?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/linux-%23FCC624.svg?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
</p>

## Education & certifications

- **M.S. Cybersecurity & Information Assurance** · Western Governors University · Completed 2026
- **B.S. Computer Science** · California State University, Sacramento · Completed
- **SecurityX (CAS-005)** · CompTIA · 2026
- **PenTest+ (PT0-003)** · CompTIA · 2026
- **CySA+ (CS0-003)** · CompTIA · Feb 2026
- **Security+ (SY0-701)** · CompTIA · Jan 2026
- **CSIE** (Secure Infrastructure Expert) · CompTIA · Stackable credential
- **CSAP** (Security Analytics Professional) · CompTIA · Stackable credential (Security+ · CySA+)

## GitHub stats

<!-- Stats card is generated by .github/workflows/update-stats.yml and stored in-repo so it always loads (no external fetch). -->
![Jacob's GitHub stats](assets/github-stats.svg)

---

<p align="center">
  <a href="https://www.linkedin.com/in/jcook-dev">LinkedIn</a> ·
  <a href="https://jacobdcook.com">Portfolio</a> ·
  <a href="https://www.jacobdcook.com/resume.pdf">Resume</a>
  <br>
  <sub>Illustrations generated locally on my own GPU.</sub>
</p>
