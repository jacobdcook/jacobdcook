<p align="center">
  <img src="https://media.giphy.com/media/GghGKaZ8JeHJx0apQC/giphy.gif" width="200" alt="" />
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

## Three detection projects

<p><a href="https://github.com/jacobdcook/wazuh-ransomware-early-warning"><img src="assets/field/wazuh-two-snakes.webp" align="left" width="330" alt="Two engraved plates side by side for the Wazuh ransomware early-warning pack: a venomous snake with its mouth open on the left and a harmless gopher snake in nearly the same coiled pose on the right, hard to tell apart at a glance." /></a>
<a href="https://github.com/jacobdcook/wazuh-ransomware-early-warning"><b>Wazuh ransomware early-warning pack</b></a><br>
ATT&amp;CK-mapped Wazuh and Sysmon rules that alert on ransomware's warning signs, like shadow-copy deletion, before the whole fleet is locked. 12 rules, 59 passing tests, synthetic lab data.<br>
<b>Harmless look-alike</b> (the snake on the right): backup software that legitimately prunes shadow copies.<br clear="left" /></p>

<p><a href="https://github.com/jacobdcook/stryker-intune-detection-pack"><img src="assets/field/stryker-great-horned-owl.webp" align="left" width="330" alt="Engraved plate of a great horned owl, ear tufts raised, staring straight out, for the Stryker / Intune detection pack." /></a>
<a href="https://github.com/jacobdcook/stryker-intune-detection-pack"><b>Stryker / Intune detection pack</b></a><br>
Detection-as-code for Intune admin abuse: 6 Sigma rules mapped to MITRE ATT&amp;CK, Sentinel KQL and response playbooks, modeled on the March 2026 Stryker attack.<br>
<b>Look-alike:</b> routine admin wipes. Checked against each admin's usual pattern, it caught 20 of 20 bad wipes and stayed quiet on 80 of 80 routine ones (lab, synthetic data).<br clear="left" /></p>

<p><a href="https://github.com/jacobdcook/ad-attack-lab"><img src="assets/field/ad-lab-scent-hound.webp" align="left" width="330" alt="Engraved plate of a scent hound following a trail with its nose to the ground, for the Active Directory attack lab." /></a>
<a href="https://github.com/jacobdcook/ad-attack-lab"><b>Active Directory attack lab</b></a><br>
A deliberately vulnerable Active Directory domain I attack end to end (BloodHound, Kerberoasting, DCSync), with a detection for each step.<br>
<b>Look-alike:</b> real domain controllers copy the directory too, so the DCSync alert allowlists the lab's own DC.<br clear="left" /></p>

<sub>All three are home-lab projects on lab or synthetic data, separate from any employer systems.</sub>

## How I approach the work

- **A detection without documented false positives is just future noise.** In the Intune pack's lab test, the plain wipe rule fired on all 100 synthetic events, routine wipes included; checking each admin's usual pattern is what cut it down to the real ones.
- **Keep changes in version control and check behavior with repeatable tests.** In lab testing, a PowerShell variant slipped past the ransomware pack's shadow-copy rule, so I added synthetic samples, widened the rule and wrote a regression test for it.
- **Automate repeated steps and make failures visible to the person responsible.** This page's Recently shipped list and stats card rebuild every day through a GitHub Actions workflow; if the main GitHub API calls fail, the stats script exits with an error, so the run fails visibly and the last good card stays up instead of an error card.

## Recently shipped

<!-- RECENT-WORK:START -->
- **[network-behavior-analyzer](https://github.com/jacobdcook/network-behavior-analyzer/commit/2387fa483069f4c1331bb0c917eb5047465974b3)** — Add Rejetto HFS CVE-2026-61500 forged-cookie and relay detections · *Dec 1, 2026*
- **[aws-identity-detection-lab](https://github.com/jacobdcook/aws-identity-detection-lab/commit/d65dfeacdf2426189335f3bb44acdb89fc630b5c)** — Add secrets harvesting detection (T1555.006) with denied-recon context · *Nov 21, 2026*
- **[stryker-intune-detection-pack](https://github.com/jacobdcook/stryker-intune-detection-pack/commit/cd571d44fa28f5585d4641c7ae2f2b967d795a7d)** — Match Stryker statement wording in README · *Oct 3, 2026*
- **[aws-identity-detection-lab](https://github.com/jacobdcook/aws-identity-detection-lab/commit/8945aee48e37a8e29d9c6215121d28e777e128a0)** — Genericize detection framing line in README · *Oct 3, 2026*
- **[stryker-intune-detection-pack](https://github.com/jacobdcook/stryker-intune-detection-pack/commit/2b210c6cb4db7137b3793efcdd39cf891e93dcdb)** — Frame Stryker figures as attacker claims and add citations · *Oct 3, 2026*
<!-- RECENT-WORK:END -->

<sub>Auto-updated daily by [a GitHub Actions workflow](.github/workflows/update-stats.yml) — the same detection-as-code habit, applied to this page.</sub>

<p align="center">
  <a href="https://jacobdcook.com"><img src="assets/field/redwood-lookout.webp" width="640" alt="Hand-colored engraving of a redwood grove opening onto a foggy valley, with a fire lookout on a far hill lighting its signal fire. Links to my portfolio at jacobdcook.com." /></a>
</p>

## In the field: detection & blue team

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/blue-team-soc-monitoring-lab"><img src="assets/field/blue-team-mountain-lion.webp" width="220" alt="Engraved plate of a mountain lion resting on a rock ledge above a valley, for the Blue Team SOC Monitoring Lab." /></a>
<br><b><a href="https://github.com/jacobdcook/blue-team-soc-monitoring-lab">Blue Team SOC Monitoring Lab</a></b>
<br>Wazuh SIEM in Docker: brute-force detection and alert triage, written up with rule IDs.
</td>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/soar-incident-orchestrator"><img src="assets/field/soar-raven.webp" width="220" alt="Engraved plate of a raven on a branch holding a small tool in its beak, for the SOAR-lite IR Orchestrator." /></a>
<br><b><a href="https://github.com/jacobdcook/soar-incident-orchestrator">SOAR-lite IR Orchestrator</a></b>
<br>Takes in SIEM alerts and runs automated response playbooks.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/okta-detection-engine"><img src="assets/field/okta-hawkmoth.webp" width="220" alt="Engraved plate of a death's-head hawkmoth with skull-like markings, wings spread, for the Okta Detection Engine." /></a>
<br><b><a href="https://github.com/jacobdcook/okta-detection-engine">Okta Detection Engine</a></b>
<br>Python detections for MFA fatigue, impossible travel and other identity attacks.
</td>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/aws-identity-detection-lab"><img src="assets/field/aws-stellers-jay.webp" width="220" alt="Engraved plate of a Steller's jay carrying a seed in its beak, for the AWS Identity Detection Lab." /></a>
<br><b><a href="https://github.com/jacobdcook/aws-identity-detection-lab">AWS Identity Detection Lab</a></b>
<br>Python detections on synthetic CloudTrail-style events, checked with pytest.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/network-behavior-analyzer"><img src="assets/field/network-pallid-bat.webp" width="220" alt="Engraved plate of a pallid bat in flight, for the Network Behavior Analyzer." /></a>
<br><b><a href="https://github.com/jacobdcook/network-behavior-analyzer">Network Behavior Analyzer</a></b>
<br>Detects C2 beaconing and data exfiltration from network behavior.
</td>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/Phishing-Analysis-Lab"><img src="assets/field/phishing-anglerfish.webp" width="220" alt="Engraved plate of an anglerfish dangling a glowing lure, for the Phishing Analysis Lab." /></a>
<br><b><a href="https://github.com/jacobdcook/Phishing-Analysis-Lab">Phishing Analysis Lab</a></b>
<br>Phishing triage: headers, links, VirusTotal checks, analyst report.
</td>
</tr>
</table>

Also: **[GPU hash-cracking lab](https://github.com/jacobdcook/gpu-hash-cracking)** (password cracking on an RTX 4090 with matching blue-team detections, synthetic data) · **[Security+ Learning Lab](https://github.com/jacobdcook/security-plus-labs)** · **[TCM SOC 101 Notes](https://github.com/jacobdcook/tcm-soc-101-lab-notes)** (hands-on labs and course notes).

## Cloud, logs & risk

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/cloud-security-auditor"><img src="assets/field/cloud-auditor-condor.webp" width="220" alt="Engraved plate of a condor soaring with wings spread, for the Cloud Security Auditor." /></a>
<br><b><a href="https://github.com/jacobdcook/cloud-security-auditor">Cloud Security Auditor</a></b>
<br>Finds risky settings in Terraform files and live Azure, with suggested fixes.
</td>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/Azure-Cloud-Hardening-Lab"><img src="assets/field/azure-desert-tortoise.webp" width="220" alt="Engraved plate of a desert tortoise in its heavy shell, for the Azure Cloud Hardening Lab." /></a>
<br><b><a href="https://github.com/jacobdcook/Azure-Cloud-Hardening-Lab">Azure Cloud Hardening Lab</a></b>
<br>Hardened, secure Azure infrastructure deployed with Terraform.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/ai-log-auditor"><img src="assets/field/ai-log-woodpecker.webp" width="220" alt="Engraved plate of a woodpecker on a log drilled full of holes, for the AI Log Auditor." /></a>
<br><b><a href="https://github.com/jacobdcook/ai-log-auditor">AI Log Auditor</a></b>
<br>Log analysis with LLM-assisted triage summaries and automated PDF reports.
</td>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/vuln-prioritizer"><img src="assets/field/vuln-red-tailed-hawk.webp" width="220" alt="Engraved plate of a red-tailed hawk on a stump scanning a field, for the Vuln Prioritizer." /></a>
<br><b><a href="https://github.com/jacobdcook/vuln-prioritizer">Vuln Prioritizer</a></b>
<br>Ranks vulnerabilities by real-world risk (CISA KEV, EPSS), not CVSS alone.
</td>
</tr>
</table>

## Closer to home: AI & desktop tools

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/G3-GPT"><img src="assets/field/g3-gpt-woodrat.webp" width="220" alt="Engraved plate of a woodrat beside its nest of gathered sticks, cones and trinkets, for G3-GPT." /></a>
<br><b><a href="https://github.com/jacobdcook/G3-GPT">G3-GPT: Document Retrieval</a></b>
<br>Capstone: document search (RAG) with Azure SSO and role-based access.
</td>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/synapse"><img src="assets/field/synapse-mockingbird.webp" width="220" alt="Engraved plate of a mockingbird singing on a branch, for Synapse AI Chat." /></a>
<br><b><a href="https://github.com/jacobdcook/synapse">Synapse AI Chat</a></b>
<br>Desktop chat client for local Ollama models.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/voxflow"><img src="assets/field/voxflow-tree-frog.webp" width="220" alt="Engraved plate of a green tree frog calling with its throat puffed out, for Voxflow." /></a>
<br><b><a href="https://github.com/jacobdcook/voxflow">Voxflow</a></b>
<br>Hold a key, speak, release: local push-to-talk dictation.
</td>
<td width="50%" valign="top">
<a href="https://github.com/jacobdcook/murmur"><img src="assets/field/murmur-starlings.webp" width="220" alt="Engraved plate of a starling murmuration swirling over a marsh at dusk, for Murmur." /></a>
<br><b><a href="https://github.com/jacobdcook/murmur">Murmur</a></b>
<br>Local streaming text-to-speech for Claude Code.
</td>
</tr>
</table>

Also: **[Whisper Transcribe](https://github.com/jacobdcook/whisper-transcribe)** (local faster-whisper + CUDA transcription) · **[Claude Code Skills](https://github.com/jacobdcook/claude-skills)** (reusable skill packs for session memory, wrap-up, and multi-system agent workflows).

## Products (beta)

**[CareerHound](https://github.com/jacobdcook/careerhound-releases)** — desktop career workflow app (LinkedIn export import, draft review, manual-send queue). Source is private during beta; public Windows/macOS/Linux builds live in [careerhound-releases](https://github.com/jacobdcook/careerhound-releases).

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
  <sub><i>A pocket field guide to my projects: the engraved illustrations were generated locally on my own GPU, in the same style as <a href="https://jacobdcook.com">jacobdcook.com</a>.</i></sub>
</p>
