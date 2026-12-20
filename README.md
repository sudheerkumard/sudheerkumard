<div align="center">

# Sudheer Kumar

**Cybersecurity Expert · Cloud Security · IT/OT/IIoT · Agentic AI Security · Responsible AI · DevSecOps**

Founder &amp; builder of the **RAT Flea Cyber** product family — open-source and commercial security platforms for critical infrastructure, code, cloud and authorized testing.

[![Profile](https://img.shields.io/badge/GitHub-sudheerkumard-0b5fa5?style=for-the-badge&labelColor=0c1218&logo=github&logoColor=white)](https://github.com/sudheerkumard)
[![Website](https://img.shields.io/badge/Web-ratfleacyber.com-0b5fa5?style=for-the-badge&labelColor=0c1218&logo=googlechrome&logoColor=white)](https://ratfleacyber.com)
[![DevSec](https://img.shields.io/badge/Docs-devsec.ratfleacyber.com-0b5fa5?style=for-the-badge&labelColor=0c1218)](https://devsec.ratfleacyber.com)

</div>

---

## About

I build security platforms that operators can actually run. My work spans worlds that rarely meet: **IT/OT/IIoT Cyber Security & critical infrastructure** (where a wrong command can stop a plant) and **modern software supply chains** (where a wrong dependency can stop a company). The RAT Flea Cyber family is the bridge — one brand, one design language, one honest capability status for everything.

- **Focus:** OT/IIoT SIEM + SOAR, DevSecOps CNAPP, authorized penetration testing, threat modelling, security education.
- **Approach:** safety invariants enforced in code, config-driven engines, air-gapped by default, honest capability status (implemented / validated / planned / commercial).
- **Stack:** Python · FastAPI · React/TypeScript · PostgreSQL · OpenSearch · Docker · Kubernetes.
- **Open source:** Apache-2.0 (Cortex community) and AGPL-3.0 (DevSecOps community). Enterprise editions add scale, governance and integration.

## Start here

Three products, one story. Pick where your risk is.

```text
nervve-devsecops  ->  Rat-Flea-PenTest  ->  ratflea-cortex
(scan IT/cloud)      (prove real risk)      (detect & respond OT/IIoT)
        \                  |                  /
         +---- one asset inventory, one risk score ----+
```

| Step | Product | What it does | Start |
| --- | --- | --- | --- |
| 1 | **RAT Flea DevSec** | Scan code, dependencies, secrets, IaC, containers and cloud. 17 engines and one policy gate. | [nervve-devsecops](https://github.com/sudheerkumard/nervve-devsecops) · [docs](https://devsec.ratfleacyber.com) |
| 2 | **RAT Flea PenTest** | Prove the risk with scope-gated testing, evidence-based validation and reports. | [Rat-Flea-PenTest](https://github.com/sudheerkumard/Rat-Flea-PenTest) |
| 3 | **RAT Flea Cortex** | Detect, correlate and respond safely in OT, IIoT and IoT. 8 engines, 261 detections, 812 protocols. | [ratflea-cortex](https://github.com/sudheerkumard/ratflea-cortex) |

**Try it now:** Cortex in about 10 minutes with Docker. DevSec in 60 seconds with `./demo/start-demo.sh`. PenTest with `docker compose up --build`.

## Product family

| Product | What it does | Edition | Repo |
| --- | --- | --- | --- |
| **RAT Flea Cortex** | Single platform securing IT, OT and IIoT/IoT together. Reads OT protocols down to the process variable. Eight detection engines, 261 detections, 812 protocols, OT-safe response with safety invariants enforced in code. | Community (Apache-2.0) + Enterprise | [ratflea-cortex](https://github.com/sudheerkumard/ratflea-cortex) |
| **RAT Flea DevSec** | DevSecOps and cloud-native application protection in one platform. 17 engines (SAST, SCA, secrets, IaC, CI/CD, DAST, CSPM, KSPM, CIEM, runtime), 1000 rules, one risk score and one policy gate, from commit to running container. Air-gap ready. | Community (AGPL-3.0) + Enterprise | [nervve-devsecops](https://github.com/sudheerkumard/nervve-devsecops) |
| **RAT Flea PenTest** | Authorized penetration testing operations workspace. Scope-gated testing, evidence-based validation, attack paths, compliance mapping and reports. Multi-tenant, encrypted at rest. | Community (AGPL-3.0) + Enterprise | [Rat-Flea-PenTest](https://github.com/sudheerkumard/Rat-Flea-PenTest) |
| **Data Kavach** | AI-native Data Loss Prevention across endpoints, cloud, SaaS, APIs and GenAI tools. Detects leakage, shadow AI, insider threats; secures prompts, RAG pipelines and AI interactions. | Community + Enterprise | [DataKavachAI](https://github.com/sudheerkumard/DataKavachAI) |
| **RAT Flea Threat Modelling** | Ready-to-run threat modelling platform. Takes an architecture image and/or text summary, sends it to a vision-capable model, produces an HTML report with threat-mapping diagrams and a gap register mapped to STRIDE, CIS v8.1, NIST CSF 2.0/800-53, MCSB and OWASP Top 10. | Community | [Threat-Modelling-Platform](https://github.com/sudheerkumard/Threat-Modelling-Platform) |
| **RAT Flea Academy** | Security learning platform — courses, labs and assessments for defenders and testers. | Community | [nerve-security-academy](https://github.com/sudheerkumard/nerve-security-academy) |
| **EASM Engine** | External attack surface management engine — discovery, fingerprinting and risk scoring. | Community | [EASM-Engine](https://github.com/sudheerkumard/EASM-Engine) |
| **OT Attack Surface** | OT-focused attack surface management for industrial environments. | Community | [nerve-ot-asm](https://github.com/sudheerkumard/nerve-ot-asm) |
| **Reflex GRC** | Governance, risk and compliance automation with continuous control evidence. | Community | [nerve-reflex-grc](https://github.com/sudheerkumard/nerve-reflex-grc) |
| **AppSec Kavach** | Application security platform for modern development teams. | Community | [kavach-appsec](https://github.com/sudheerkumard/kavach-appsec) |
| **Frontier AI Defense** | Defense tooling for frontier AI systems and agentic workloads. | Community | [frontier-ai-defense](https://github.com/sudheerkumard/frontier-ai-defense) |
| **OT Lab** | Hands-on OT security lab environment for training and research. | Community | [OT-LAB](https://github.com/sudheerkumard/OT-LAB) |

## Why RAT Flea Cyber

- **Safety invariants in code**, not in policy or prompts. The controller-write ban and autonomy ceiling are enforced in code, outside any model or config update.
- **Config-driven engines.** Detection, response, connectors and UI come from one schema-validated configuration. A new detection is a config change, not a code release.
- **Physics-aware detection.** Rate-of-change, cross-tag interlock, safety-trip tamper and flatline models flag protocol-valid but physically implausible commands.
- **OT-safe response.** Every process-adjacent action is simulated before it acts. Safety tiers 0–3 limit what can run automatically.
- **Air-gapped by default.** Local AI, offline feeds, no calls to external services. All data stays in your environment.
- **Honest capability status.** Every headline capability is marked implemented, validated, planned or commercial. No marketing fiction.

## Tech stack

| Layer | Technology |
| --- | --- |
| **Backend** | Python 3.11+, FastAPI, Pydantic, SQLAlchemy, PostgreSQL |
| **Frontend** | React 18, TypeScript, Tailwind CSS, Vite |
| **Detection / engines** | Config-driven YAML engines, physics models, learned baselines |
| **Data** | PostgreSQL, OpenSearch, S3/MinIO cold archive |
| **Sensor / OT** | Passive PCAP capture, 812-protocol recognition, STIX/TAXII/MISP feeds |
| **Deployment** | Docker Compose, Kubernetes, Caddy TLS, Keycloak SSO |
| **CI** | GitHub Actions |

## Get involved

- ⭐ Star the repos you find useful — it helps others discover them.
- 🐛 Report issues and feature requests on the relevant repository.
- 🔐 Report vulnerabilities privately — see each repo's `SECURITY.md`.
- 🤝 Contributions welcome: detections, protocol coverage, parsers, bug fixes, docs and tests. Sign off commits with DCO (`git commit -s`).

## Connect

- 🌐 Website: [ratfleacyber.com](https://ratfleacyber.com)
- 📚 DevSec docs: [devsec.ratfleacyber.com](https://devsec.ratfleacyber.com)
- 🐙 GitHub: [@sudheerkumard](https://github.com/sudheerkumard)

---

<div align="center">

**Building security platforms that operators can actually run.**

© 2026 Sudheer Kumar · RAT Flea Cyber

</div>
