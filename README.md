<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud Security Monitoring — Cloud SIEM, CDR, XDR, and eBPF Runtime Detection Banner" width="100%"/>
</p>

# Awesome-Cloud-Security-Monitoring

## Top Cloud Security Monitoring Tools Ecosystem



<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Security-Monitoring?style=social" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Security-Monitoring?style=social" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Security-Monitoring" alt="Issues"/>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>



---



# 🚀 Awesome Cloud Security Monitoring



> 🌟 A curated directory of leading Cloud Security Monitoring platforms, Cloud SIEM, CDR, & XDR suites, and open-source SIEM/XDR (`Wazuh`, `Security Onion`, `Graylog`), eBPF runtime threat detection (`Falco`, `Cilium Tetragon`, `Aqua Tracee`), detection-as-code (`Sigma`, `Panther/StreamAlert`, `Matano`), and network intrusion & threat intel (`Suricata`, `Zeek`, `MISP`, `TheHive`) repositories.



---



## 📌 Overview



Modern **Cloud Security Monitoring** continuously detects, correlates, and responds to active threats across cloud control planes (**AWS CloudTrail**, **Azure Activity Logs**, **GCP Audit Logs**), Kubernetes clusters, Linux/Windows workloads, and identity providers. Combining **Cloud Security Information & Event Management (Cloud SIEM)**, **Cloud Detection & Response (CDR)**, **Extended Detection & Response (XDR)**, and **Detection-as-Code**, security teams achieve sub-minute Mean Time to Detect (MTTD) and automated incident containment.



This repository tracks the modern Cloud Security Monitoring landscape across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise Cloud SIEM, CDR, XDR, and AI-driven security monitoring suites (e.g., Microsoft Sentinel, CrowdStrike Falcon Next-Gen SIEM, Datadog Cloud SIEM, Wiz Defend, Cisco Splunk Cloud, FortiCNAPP / Lacework, SentinelOne Singularity AI SIEM, Sysdig Secure, Sumo Logic Cloud SIEM, Panther).

- 🛠️ **Open-Source GitHub Projects**: Unified SIEM & XDR platforms (`Wazuh`, `Security Onion`, `OpenSearch Security Analytics`, `Graylog`), eBPF runtime threat detection (`Falco`, `Cilium Tetragon`, `Aqua Tracee`, `osquery`), Detection-as-Code & serverless security lakes (`Sigma`, `Matano`, `YARA`), network IDS/NSM (`Suricata`, `Zeek`), and SOAR & threat intelligence (`MISP`, `Velociraptor`, `Shuffle`).



---



## 📑 Table of Contents



- [💡 Core Cloud Security Monitoring Concepts](#-core-cloud-security-monitoring-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core Cloud Security Monitoring Concepts



| Concept / Layer | Full Form / Mechanism | Primary Focus |

|:---|:---|:---|

| **Cloud SIEM & Security Data Lakes** | Security Information & Event Management on Decoupled Object Storage (`Parquet/Iceberg`) | 📊 Ingesting high-volume CloudTrail, VPC Flow, DNS, and Okta/Entra logs at scale without legacy ingestion taxes. |

| **CDR, XDR & eBPF Runtime Detection** | Cloud Detection & Response + Kernel Syscall Telemetry (`Falco`, `osquery`) | ⚡ Detecting privilege escalation, crypto-mining, container escapes, and anomalous API calls in real time. |

| **Detection-as-Code & Automated SOAR** | Version-Controlled Rules (`Sigma`, `Python`, `YARA`) + Automated Playbooks | 🤖 Testing, reviewing, and deploying threat-hunting rules via Git CI/CD while auto-isolating compromised cloud keys/hosts. |



---



## 📊 Sector Overview & Market Dynamics



> The global **Cloud Security Monitoring, Cloud SIEM, CDR, and XDR** market exceeds **$24 billion+** in 2026 and is projected to surpass **$62 billion by 2033** (**14.6%+ CAGR**), driven by AI SOC copilots, OCSF (Open Cybersecurity Schema Framework) data lakes, and real-time Cloud Detection & Response (CDR).
>
> **Market Structure:** The sector is **moderately fragmented** rather than winner-take-all. Enterprise leaders (**Microsoft Sentinel**, **Cisco Splunk Cloud**, **CrowdStrike**, **FortiCNAPP**, **Datadog**, **Wiz**, **SentinelOne**) anchor commercial deployments, while organizations frequently pair them with specialized open-source platforms (**Wazuh**, **Falco**, **Sigma**, **Suricata**, **Zeek**, **osquery**) to avoid vendor lock-in and control ingestion costs.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud Security Monitoring, Cloud SIEM, CDR, and XDR platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Monitored Telemetry & Detection Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Microsoft Sentinel](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Cloud-native SIEM and SOAR platform powered by Microsoft Security Copilot, unified Defender XDR, and security data lake tiers. | Azure, AWS, GCP, M365, Entra ID, Palo Alto, Syslog/CEF; MITRE ATT&CK analytics & SOAR | **Pay-as-you-go** (Analytics Logs from **~$4.30/GB**; Commitment tiers from **$296/day** for 100 GB/day) | **Permanent Free Tier**: Office 365 & Azure Activity logs **free forever** + **31-day free trial** (up to 10 GB/day) |

| **[Cisco Splunk Cloud Platform (& Enterprise Security)](https://splunk.com)** | **~$220B+ Parent Market Cap** (NASDAQ: CSCO; $28B acquisition) | 🟢 Enterprise Cloud SIEM and security analytics powerhouse featuring SPL querying, Risk-Based Alerting (RBA), and SOAR automation. | AWS, Azure, GCP, Kubernetes, Network Firewalls, Endpoint EDR, 2,500+ Splunkbase apps | **Workload / Ingest-based** (Starts around **~$150/GB/day** annual ingest or SVC compute-unit tiers) | **No permanent free tier**; **14-day Splunk Cloud free trial** (up to 5 GB/day ingest) |

| **[CrowdStrike Falcon Next-Gen SIEM & Cloud](https://crowdstrike.com)** | **~$90B+ Public Market Cap** (NASDAQ: CRWD) | 🦅 AI-native Cloud SIEM, CDR, and XDR platform unifying Falcon endpoint/cloud telemetry with Charlotte AI autonomous investigation. | AWS CloudTrail, Azure, GCP, Kubernetes, CrowdStrike Falcon sensors, Okta, Zscaler | **Ingest / Asset-based** (Starts around **~$10–$22+/asset/month** + third-party data ingest tiers) | **No permanent free tier**; **15-day full-platform free trial** with cloud threat detection |

| **[FortiCNAPP (formerly Lacework)](https://fortinet.com)** | **~$75B+ Parent Market Cap** (NASDAQ: FTNT; acquired Lacework) | 🔷 Behavioral cloud security monitoring platform utilizing **Polygraph®** unsupervised ML to baseline cloud API, process, and network activity. | AWS, Azure, GCP, Kubernetes, Linux/Windows workloads, IAM identities, FortiGate | **Workload-based** (Enterprise subscription starting around **~$15–$25+/workload/month** scaled by vCPUs) | **No permanent free tier**; **14-day free trial** with automated cloud anomaly baselining |

| **[Datadog Cloud SIEM & Security](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Real-time Cloud SIEM and workload threat monitoring analyzing operational logs, cloud audit trails, and eBPF kernel events in one stream. | AWS, Azure, GCP, Kubernetes, Docker, Okta, GitHub, Linux/Windows; OOTB detection rules | **$5/million analyzed log events** (Cloud SIEM ingested & indexed; CSM Pro **$15/host/month**) | **No permanent free tier**; **14-day full-feature free trial** across Cloud SIEM & CSM |

| **[Wiz (Wiz Defend & Sensor)](https://wiz.io)** | **$32B Acquisition Scale** (Alphabet / Google acquisition) | 🧙 Cloud Detection & Response (CDR) correlating live cloud control-plane logs and eBPF runtime events with the Wiz Security Graph. | AWS CloudTrail, Azure, GCP, Kubernetes, Linux runtime sensor, identity & AI workloads | **Workload-based** (Annual enterprise contracts starting around **~$25,000+/year** metered by cloud workloads) | **No permanent free tier**; **14-day guided PoC / free trial** with cloud detection & graph risk assessment |

| **[SentinelOne Singularity AI SIEM & Cloud](https://sentinelone.com)** | **~$6B–$8B+ Public Market Cap** (NYSE: S) | 💜 Autonomous AI SIEM and Cloud Workload Security platform powered by Purple AI and hyper-fast Singularity Data Lake ingestion. | AWS, Azure, GCP, Kubernetes, Linux/Windows, Okta, Palo Alto, OCSF open telemetry | **Ingest / Workload-based** (Singularity Cloud Workload from **~$15–$25/workload/mo**; AI SIEM by TB/day) | **No permanent free tier**; **14-day guided free trial** with Purple AI & Cloud Security live environment |

---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

| Repository | Category | Focus & Core Capabilities |
|:---|:---|:---|
| 🐦 **[osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers) | **Endpoint & Cloud Telemetry** | SQL-powered operating system instrumentation, monitoring, and analytics for Linux, macOS, and Windows. |
| 🛡️ **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers) | **Unified XDR & SIEM** | Open-source security platform providing XDR, SIEM, FIM, vulnerability detection, and cloud security monitoring (AWS, Azure, GCP). |
| 🦅 **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers) | **eBPF Runtime Detection** | CNCF-graduated cloud-native runtime security engine detecting anomalous Kubernetes, container, and Linux syscall activity. |
| 📜 **[Sigma](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers) | **Detection-as-Code** | Generic, open signature format for SIEMs enabling portable threat-hunting and detection rules across cloud and endpoint logs. |
| 🌐 **[Zeek](https://github.com/zeek/zeek)** [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers) | **Network Security Monitoring** | Powerful network analysis framework producing high-level protocol logs and behavioral telemetry for threat hunting. |
| 🦈 **[Suricata](https://github.com/OISF/suricata)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers) | **Network IDS / IPS** | High-performance, multi-threaded network threat detection engine supporting real-time IDS, IPS, and NSM. |
| 🔍 **[MISP](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers) | **Threat Intelligence (TIP)** | Open-source threat intelligence sharing platform for correlating IOCs, threat actors, and cloud attack patterns. |
| 🐝 **[Cilium Tetragon](https://github.com/cilium/tetragon)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers) | **eBPF Security Observability** | eBPF-based security observability and runtime enforcement for Kubernetes, containers, and cloud-native workloads. |
| 🦖 **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers) | **DFIR & Endpoint Monitoring** | Advanced digital forensics and incident response (DFIR) tool for rapid endpoint visibility and threat hunting at scale. |
| 🧅 **[Security Onion](https://github.com/Security-Onion-Solutions/securityonion)** [![GitHub_Stars](https://img.shields.io/github/stars/Security-Onion-Solutions/securityonion?style=social&color=white)](https://github.com/Security-Onion-Solutions/securityonion/stargazers) | **NSM & Enterprise SIEM** | Turnkey Linux distribution for threat hunting, enterprise security monitoring, and log management. |
| 🔎 **[Aqua Tracee](https://github.com/aquasecurity/tracee)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers) | **eBPF Runtime Security** | Linux runtime security and forensics tool using eBPF to trace system calls and detect container/cloud threats. |
| 🏔️ **[Matano](https://github.com/matanolabs/matano)** [![GitHub_Stars](https://img.shields.io/github/stars/matanolabs/matano?style=social&color=white)](https://github.com/matanolabs/matano/stargazers) | **Serverless Security Data Lake** | Open-source serverless security data lake for AWS built on Apache Iceberg, OCSF, and Python detection-as-code. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Security-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Security-Monitoring&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Security Monitoring**! 🙏 If you find this curated directory helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security and DevSecOps community
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add new **Cloud Security Monitoring**, **Cloud SIEM**, **CDR**, **XDR**, or **eBPF runtime detection** tools, update pricing tiers, or refine open-source benchmarks.

---

## ⚖️ Disclaimer

Pricing, market caps, and Stars_Counts are provided for informational purposes and may change over time. Always verify current pricing and licensing directly with the respective vendor or repository.
