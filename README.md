<div align="center">

```
██████╗ ██████╗  ██████╗ ███╗   ██╗ █████╗
██╔══██╗██╔══██╗██╔═████╗████╗  ██║██╔══██╗
██║  ██║██████╔╝██║██╔██║██╔██╗ ██║███████║
██║  ██║██╔══██╗████╔╝██║██║╚██╗██║██╔══██║
██████╔╝██║  ██║╚██████╔╝██║ ╚████║██║  ██║
╚═════╝ ╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝╚═╝  ╚═╝
```

# Dr0na — Zero Trace

**Free. AI-powered. Open source. Endpoint protection for every human on the planet.**

*No black boxes. No cloud uploads. No bullshit.*

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-blue)]()
[![Status](https://img.shields.io/badge/status-POC%20in%20progress-orange)]()
[![Built with](https://img.shields.io/badge/built%20with-Go%20%2B%20eBPF%20%2B%20ONNX-purple)]()

</div>

---

## What is Dr0na?

Dr0na is a lightweight, AI-native endpoint detection and response (EDR) agent that runs entirely on your machine. No telemetry sent to anyone. No subscription. No enterprise sales rep. Just protection — for a hospital in rural India, an NGO in Kenya, a startup in São Paulo, or your own Linux box at home.

CrowdStrike costs $15/endpoint/month. Microsoft Defender feeds your data to Microsoft. Wazuh takes 3 days to set up correctly.

**Dr0na installs in one command and tells you everything it does.**

---

## The Zero Trace Promise

Zero Trace means two things and we mean both of them:

**For attackers** — malware, credential thieves, ransomware operators leave zero trace of success on a Dr0na-protected endpoint. We catch the behavior before the damage.

**For your data** — your telemetry, your events, your model inputs stay on your machine. Zero trace of your data leaves your endpoint. Ever. By design, not by policy.

Every event Dr0na collects is stored locally in plain JSON. You can read it, delete it, export it, or audit it anytime. The model's reasoning for every alert is logged alongside the alert itself. No black boxes.

---

## What Dr0na catches

| Threat | Detection method |
|---|---|
| Malware execution | YARA rules + behavioral AI scoring |
| Credential theft (LSASS, /etc/passwd) | eBPF syscall hooks + Sigma rules |
| Reverse shells | Process tree analysis + connection behavior |
| Persistence drops (cron, rc.local, systemd) | File write hooks + path allowlisting |
| Living-off-the-land attacks | Parent-child process anomaly detection |
| Malicious browser extensions | Extension permission monitoring |
| Drive-by downloads | File hash reputation + behavior scoring |
| Lateral movement | Network connection + process correlation |

---

## How it works

```
┌─────────────────────────────────────────────┐
│              Dr0na Agent                    │
│                                             │
│  eBPF Sensors                               │
│  ├── Process monitor  (execve, fork, kill)  │
│  ├── File write hooks (/etc, /tmp, cron)    │
│  └── Network hooks    (tcp_connect + PID)   │
│              │                              │
│              ▼                              │
│  Detection Engine                           │
│  ├── YARA rules    (known malware IOCs)     │
│  ├── Sigma rules   (behavioral patterns)    │
│  └── ONNX AI model (anomaly scoring)        │
│              │                              │
│              ▼                              │
│  Alert Output                               │
│  └── JSON  →  MITRE ATT&CK mapped          │
│              tactic + technique             │
│              confidence score              │
│              full process tree             │
└─────────────────────────────────────────────┘
```

Everything runs locally. Nothing phones home.

---

## Performance targets

| Metric | Target |
|---|---|
| CPU overhead (idle) | < 2% |
| CPU overhead (active scan) | < 8% |
| RAM footprint | < 30 MB |
| Alert latency | < 3 seconds |
| Install time | < 60 seconds |

---

## Quick start

```bash
# Install Dr0na (Linux, requires root for eBPF)
curl -sSL https://dr0na.io/install.sh | sudo bash

# Start the agent
sudo dr0na start

# Check status
dr0na status

# View your local alert log
dr0na alerts

# See everything Dr0na has collected about YOUR machine
dr0na transparency

# Export your full telemetry dataset
dr0na export --format json > my_data.json
```

---

## The transparency vault

Run `dr0na transparency` and you see exactly what we see. Every process event. Every file write. Every network connection. Every feature the AI model used to score an alert. Every rule that fired and why.

This is not a feature. This is a promise. Your data is yours. We are just the eyes.

---

## Alert format

Every Dr0na alert is human-readable by design:

```json
{
  "timestamp": "2026-05-18T14:32:01Z",
  "severity": "critical",
  "title": "Credential access — LSASS memory read",
  "mitre_tactic": "Credential Access",
  "mitre_technique": "T1003.001",
  "confidence": 0.94,
  "detection_method": ["sigma_rule:lsass_memory_read", "ai_anomaly_score"],
  "ai_reasoning": {
    "anomaly_score": 0.94,
    "top_features": ["unusual_parent_process", "lsass_handle_open", "no_av_process"]
  },
  "process_tree": {
    "pid": 4821,
    "name": "rundll32.exe",
    "cmdline": "rundll32.exe comsvcs.dll MiniDump",
    "parent": "cmd.exe (pid 4190)",
    "grandparent": "explorer.exe (pid 2201)"
  },
  "data_source": "ebpf_syscall",
  "raw_event_path": "~/.dr0na/events/2026-05-18/event_4821.json"
}
```

---

## Tech stack

| Component | Technology |
|---|---|
| Agent language | Go 1.22+ |
| Kernel sensors | eBPF via cilium/ebpf |
| Rule engine | go-yara + custom Sigma parser |
| AI inference | ONNX Runtime (local, no GPU needed) |
| Model type | Isolation Forest — trained on process behavior |
| Local storage | SQLite + JSON event logs |
| Browser monitor | Chrome/Firefox extension (coming v0.2) |

---

## Roadmap

- [x] Project structure + eBPF sensor foundation
- [ ] **v0.1 POC** — process, file, network sensors + YARA + Sigma + ONNX model
- [ ] **v0.2** — browser monitor extension + transparency vault UI
- [ ] **v0.3** — Windows agent (ETW-based)
- [ ] **v0.4** — BPF-LSM tamper-resistant mode (survive root compromise)
- [ ] **v0.5** — Optional LLM analyst layer (Ollama + Phi-4-mini)
- [ ] **v1.0** — stable, production-ready, single binary install

---

## Why free? Why open source?

Because a 200-bed hospital in Tier 2 India shouldn't have to choose between buying medicine and buying endpoint protection.

Because an NGO running a donation platform in Kenya deserves the same detection quality as a Fortune 500 company.

Because security should not be a luxury.

Dr0na is and will always be free for individuals, NGOs, schools, hospitals, and small organizations. The source is open so you can verify every claim we make. The data stays local so you never have to trust us — you can check for yourself.

---

## Contributing

Dr0na is built by the community, for the community. We welcome:

- Detection rules (YARA + Sigma)
- eBPF sensor improvements
- Model training data contributions
- Documentation and translations
- Bug reports and feature requests

Read [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

---

## License

MIT License — free to use, modify, and distribute. Forever.

---

## Built with purpose in Bengaluru, India.
### For the world.

*"The greatest warrior is one who protects without being asked."*

---

<div align="center">

**Dr0na — Zero Trace**
*Free AI endpoint protection. Because everyone deserves to be safe.*

[Website](https://dr0na.io) · [Docs](https://docs.dr0na.io) · [Discord](https://discord.gg/dr0na) · [Twitter](https://twitter.com/dr0nasec)

</div>
