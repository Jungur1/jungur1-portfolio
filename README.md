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
