# Jun Hyuk Won — Personal Portfolio (`jungur1-portfolio`)

Static Swiss Editorial portfolio site hosted on GitHub Pages, featuring playable browser demos, superconducting qubit electromagnetic design figures (Ansys HFSS), and FPGA RTL showcases.

- **Live Site**: https://jungur1.github.io/jungur1-portfolio/
- **GitHub Profile**: https://github.com/Jungur1
- **Contact**: [won050203@korea.ac.kr](mailto:won050203@korea.ac.kr)

## Live Demos & Documents

| Asset | Path | Live Link |
| :--- | :--- | :--- |
| **Main Portfolio** | `index.html`, `styles.css` | [Open Site](https://jungur1.github.io/jungur1-portfolio/) |
| **FPGA 3D Aim Trainer (Bit-Exact Sim)** | `demos/fpga-aim-trainer/` | [Play in Browser](https://jungur1.github.io/jungur1-portfolio/demos/fpga-aim-trainer/) |
| **120m Study Ledger (Offline PWA)** | `demos/study-ledger/` | [Launch PWA Demo](https://jungur1.github.io/jungur1-portfolio/demos/study-ledger/) |
| **Personal AI Agent System (Block Diagram)** | `demos/ai-agent-system/` | [View Diagram](https://jungur1.github.io/jungur1-portfolio/demos/ai-agent-system/) |
| **CSDTC 4Q Ring EM Cross-Verification Report** | `assets/docs/CSDTC_4Q_CrossVerification_Report_2026.pdf` | [View PDF](https://jungur1.github.io/jungur1-portfolio/assets/docs/CSDTC_4Q_CrossVerification_Report_2026.pdf) |
| **CSDTC 2Q Superconducting Qubit HFSS Report** | `assets/docs/CSDTC_HFSS_Report_2026.pdf` | [View PDF](https://jungur1.github.io/jungur1-portfolio/assets/docs/CSDTC_HFSS_Report_2026.pdf) |

## Recent Updates (2026-12-15)

- **Laptop task manager (hybrid model)** — no always-on background watcher on the laptop; the user starts work manually, sync/upload runs automatically only while the app is open, and closing the app stops everything. Package built and tested; on-device install verification pending.
- **Drive MCP server on Cloudflare Workers** — 12 tools (5 read / 7 write) with no delete/share/move/rename tools by design, metadata allowlist guards, required parent folder IDs, size caps, and content-free audit logs. 11/11 unit tests pass; PDF body reading is a documented limitation.
- **Desktop AI work queues & ops dashboard** — always-on desktop node with per-agent Q1–Q3 parallel queues, hidden execution, per-task start/finish/duration tracking, and a dashboard for the knowledge vault, pending requests, and recent notes.
- **Local LLM tool layer** — Qwen3-Coder-30B-A3B MoE via llama.cpp (avg. 24.8 tok/s, ~6.3GB VRAM) for offline classification/drafting, with 7 sandboxed vault tools (no delete tool, sensitive-note and secret blocking, 24/24 isolation tests).
- **Discord voice agent** — Node.js bot moved to the Gemini Live API with a hand-picked voice and speech rate, verified in a real voice conversation; tool integration and multi-speaker listening are in progress.
- **Messenger AI bridge hardening** — light/heavy lane separation, hard response cutoffs with progress notices, guest permission gates for personal data, and verified hands-free auto-execution in the owner's 1:1 chat.

## Repository Structure

```text
jungur1-portfolio/
├── index.html                  # Main Swiss Editorial portfolio page
├── styles.css                  # Typography, grid layout, and lightbox styling
├── assets/
│   ├── docs/                   # CSDTC HFSS technical report (PDF)
│   └── images/                 # FPGA board/sim captures & HFSS figures
└── demos/
    ├── fpga-aim-trainer/       # Standalone bit-exact FPGA raycasting browser simulator
    ├── study-ledger/           # Standalone 120m Study Ledger PWA demo
    └── ai-agent-system/        # Personal multi-agent AI system block diagram
```

## Local Preview

No build step is required. Serve the repository root with any static HTTP server:

```bash
python -m http.server 8000
# Open http://localhost:8000
```

## Deployment

Published directly from the `main` branch via GitHub Pages.

## License

MIT License — see [LICENSE](./LICENSE).
