<div align="center">

# Hey, I'm Aswin 👋

### QA engineer moving into security · Kochi, India

**Open to SOC / security analyst roles**

<p>
  <a href="https://captainco0l.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-View-2E8B57?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://captainco0l.github.io/portfolio/assets/Aswin-Sunil-CV.pdf"><img src="https://img.shields.io/badge/CV-PDF-B22222?style=for-the-badge" alt="CV (PDF)" /></a>
  <a href="https://www.linkedin.com/in/aswin-sunil80/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
</p>

</div>

## About me

I spent three years automating regression tests for Fortune 500 applications. That work taught me what "normal" looks like, so I'd notice when something wasn't. Now I'm applying the same instinct to security: training at Offenso Academy, running a Wazuh SIEM on my home network, and breaking into lab machines to learn what the alerts should have looked like.

## Security work

### 🛡️ [Pi-hole DNS Threat Detector](https://github.com/CaptainCo0L/log-analyzer-threat-detector)

Watches a home network's DNS queries in near real time and flags signs of tunneling, DGA malware, beaconing, DoH bypass and never-seen devices. Urgent alerts go to Telegram and the rest to a daily digest. Every rule has positive, negative and boundary tests.

**Stack:** Python (standard library) · Pi-hole v6 API · Docker

### 🔍 Home lab

- **Wazuh SIEM** collecting logs from Windows Server and Windows 10 machines, with a Kali box generating the attack traffic
- **Six boot2root machines rooted:** CryptoBank, GreenOptic, HF2019-Linux, Metasploitable, pwnlab and SickOS
- **HF2019-Linux, written up end to end:** [pentest report (PDF)](https://captainco0l.github.io/portfolio/assets/HF2019-Linux-pentest-report.pdf) · [walkthrough on Medium](https://medium.com/p/e8e2504acb8f)

## Also built

| Project | What it is | Built with |
|---|---|---|
| [Studio Manager](https://github.com/CaptainCo0L/studio-manager) | Self-hosted app for running an art class: schedules, attendance, fees and a parent portal | FastAPI, React, PostgreSQL, Docker |
| [Bomberman](https://github.com/CaptainCo0L/bomberman) | 4-player arcade game with AI bots, and no asset files: graphics and sound are generated in code | Rust, Bevy |
| [TuneLens](https://github.com/CaptainCo0L/tunelens) | Inspects audio files and audits music libraries (in progress) | Rust |
| [Vault Repo Sync](https://github.com/CaptainCo0L/vault-repo-sync) | Claude Code skills that keep an Obsidian vault in step with my Git repos | PowerShell |
| [BRAVIA DTS-HD over eARC](https://github.com/CaptainCo0L/bravia-dtshd-earc) | Investigation into why a Sony TV's own apps send DTS-HD MA as plain DTS | Shell |

## Toolbox

- **Security:** Wazuh, Burp Suite, Kali, packet analysis, log ingestion
- **Testing:** Selenium WebDriver, TestNG, JUnit, regression and exploratory testing
- **Languages:** Java, Python, C++, JavaScript
- **Systems:** Linux, Windows Server, Docker, Git, TrueNAS, Pi-hole
