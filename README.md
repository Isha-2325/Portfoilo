# Isha Shaha — Portfolio

Personal portfolio website for **Isha Yogesh Shaha**, a final-year (4th-year) Computer Engineering student at **Savitribai Phule Pune University (SPPU)**, Pune, India, building Python backends, machine learning features, cloud tooling, and cybersecurity applications.

## Highlights

- **Interactive 3D Hero (`Three.js r128`)** — Wireframe icosahedron, orbital rings, and starfield canvas paired with a flippable profile card.
- **Projects Showcase** — 3D tilt cards with pointer-reactive glow:
  - **CloudPilot AI** *(In progress)* — Evaluates uploaded projects or GitHub repositories for deployment readiness and generates deployment configurations using the Gemini API (`React`, `Vite`, `FastAPI`, `PostgreSQL`, `Gemini API`, `GitHub Actions`).
  - **SecureShield** — Data protection toolkit featuring authentication, text/image encryption, and a Scikit-learn password-strength model (`Python`, `Flask`, `SQLite`, `Scikit-learn`).
  - **VibeCampus** — Student database management system with authenticated REST endpoints and field-level protection (`Flask`, `MySQL`, `SQLAlchemy`).
  - **Movie Recommender** — Content-based recommender using TF-IDF vectorization and cosine similarity (`Pandas`, `TF-IDF`).
  - **EduTrack** *(Smart India Hackathon 2025, Team Lead)* — Automated biometric student attendance system.
  - **WarmthChain** — Blockchain-backed clothes donation traceability prototype (`Blockchain`, `Node.js`, `JavaScript`).
  - **VeriSound** — Audio forensics workstation concept for detecting recording tampering (`Python`, `Signal Processing`).
- **Live Browser Playground** — Client-side **Caesar Cipher** encrypt/decrypt tool and **Password Strength Estimator** (rule-based entropy calculation with actionable tips).
- **Interactive 3D Skill Sphere** — Draggable tag cloud organized across *Build*, *Learn from data*, *Protect*, and *Ship*.
- **Experience & Certifications** — Internships with Prodigy InfoTech, Tata Consultancy Services (simulation), EduSkills · Palo Alto Networks, and EduSkills · Fortinet, along with AWS Academy, Hedera, Fortinet, and Linux certifications.

## Repository Structure

```text
.
├── Isha Shaha Portfolio.html   # Single-file portfolio (HTML, CSS, JS, embedded assets)
└── README.md                   # Repository documentation
```

## Running Locally

Since the portfolio is self-contained in a single HTML file:

1. Clone the repository:
   ```bash
   git clone https://github.com/Isha-2325/Portfoilo.git
   cd Portfoilo
   ```
2. Open `Isha Shaha Portfolio.html` directly in any modern web browser, or serve it locally:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000/Isha%20Shaha%20Portfolio.html`.

> **Note:** An internet connection is recommended so Google Fonts and `three.min.js` (loaded via CDN) render with full 3D and typography support; a CSS radial fallback is included if Three.js is unavailable.

## Contact

- **Email:** `ishashaha23@gmail.com`
- **GitHub:** [github.com/Isha-2325](https://github.com/Isha-2325)
- **LinkedIn:** [linkedin.com/in/isha-shaha-345a04303](https://linkedin.com/in/isha-shaha-345a04303)
