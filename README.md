# 🌐 Rama Ferdiansyah – Personal Website (Nocturne Edition)

Welcome to my personal portfolio website repository.

This project represents my journey in **Data Engineering, Machine Learning, Cloud Technology, and Information Systems**, presented through the **Nocturne** visual identity: a calm, cinematic night-city atmosphere with clean, professional, and responsive design.

---

## 🚀 About This Project

This website was built from scratch using semantic HTML, modern CSS, and vanilla JavaScript — no framework, no build step.

It is designed to:

- Present my professional profile and background
- Highlight technical competencies and certifications
- Showcase selected projects and work experience
- Provide a direct contact channel

The goal is to demonstrate not only technical knowledge but also attention to design, structure, and usability.

---

## 🛠 Tech Stack

- **HTML5** – Semantic and structured markup
- **CSS3** – Responsive layout, custom properties, glassmorphism, media queries
- **JavaScript (Vanilla JS)** – Typing animation, mobile menu, sticky navbar, smooth scroll, scroll spy
- **Font Awesome 6.1.1** – Icons (loaded from CDNJS)
- **FormSubmit** – Contact form endpoint (`https://formsubmit.co/xman23one@gmail.com`)
- **GitHub Actions + GitHub Pages** – Deployment workflow
- **Git & GitHub** – Version control

No database, backend, package manager, bundler, linter, or test runner is used.

---

## 🎨 Nocturne Design System

| Token | Value | Usage |
|---|---|---|
| Void | `#070b14` | Main background |
| Midnight | `#101b2a` | Secondary background / navbar |
| Surface | `#142236` | Cards and panels |
| Steel | `#20364d` | Decorative elements |
| Neon Cyan | `#56c8e8` | Accent and highlights |
| Moonlight | `#a7b8d0` | Secondary text |
| Heading | `#edf4fa` | Main headings |
| Body | `#a6b5c7` | Paragraph text |
| Muted | `#71839a` | Muted metadata |

- Typography: `Roboto` as declared font with system fallback; monospace labels for technical metadata.
- Visual language: dark gradients, thin cyan borders, subtle glow, glassmorphism on the welcome panel, hover lift on cards.
- Breakpoints: `1200px`, `1080px`, `968px`, `768px`, and `668px`.
- Motion: `prefers-reduced-motion` support; background video is hidden when reduced motion is enabled.

---

## 📂 Project Structure

```text
Personal-Website-main/
│
├── index.html                          # Single-page portfolio: all sections and content
├── style.css                           # Layout, theme, components, responsive rules
├── script.js                           # Typing, mobile menu, sticky navbar, smooth scroll, scroll spy
├── document/
│   └── Rama_Ferdianyah_2026.pdf        # CV downloaded from the profile section
├── images/                             # Logo, profile photo, institution/company logos, project images
├── Video/
│   └── city-skyline.mp4                # Cinematic landing background video
├── .github/workflows/
│   └── jekyll-gh-pages.yml             # GitHub Pages build & deploy workflow
├── .gitignore                          # Ignored OS, editor, build, and env files
├── CLAUDE.md                           # Notes and working rules for AI agents
└── README.md                           # This file
```

The architecture is a **single-page static site**: `index.html` defines section order and asset references, `style.css` handles the visual system, and `script.js` adds client-side behavior after `DOMContentLoaded`. There is no routing, component framework, state store, server, or internal API.

---

## 📌 Features

- Cinematic full-screen landing with city skyline video and glassmorphism welcome panel
- Responsive navbar with mobile off-canvas menu
- Fixed/sticky navbar with scroll spy and smooth anchor scrolling
- Typing animation for dynamic roles
- Profile section ("The Resident") with photo, bio, personal info, social links, and Download CV
- Skills grouped into seven categories
- Education cards including organization (INTEL UNSRI)
- 24 certification cards
- Experience cards with responsibility bullet points
- Languages cards
- Seven project cards with external links or placeholders
- Contact form integration via FormSubmit
- `prefers-reduced-motion` support and responsive layout

---

## 📸 Sections Overview

1. **Home** – Cinematic landing: city video background, Nocturne welcome panel, and `Enter District` CTA
2. **About / The Resident** – Profile photo, dynamic roles, bio, personal information, social links, highlight cards
3. **Skills** – Technical categories (Web Development, Data Processing, ML & AI, Data Engineering, Cloud & Systems, Accounting Systems, Business Context)
4. **Education** – Universitas Sriwijaya, SMKN 1 Suak Tapeh, and INTEL UNSRI organization
5. **Certifications** – Machine learning, data engineering, cloud, and programming credentials
6. **CTA** – "Let's Build Something Useful" contact prompt
7. **Experience** – PT. Indomarco Prismatama (Indomaret Group) and BPS – Badan Pusat Statistik
8. **Languages** – Bahasa Indonesia, English, Japanese
9. **Projects** – Machine Learning Pipelines, InventoTrack, Data Engineer, Personal Website, FOX in WINTER MOON, Regsosek, Agricultural Census
10. **Contact** – Location, LinkedIn, email, and contact form
11. **Footer** – Copyright note

Navbar links: Home, About, Skills, Education, Certifications, Experience, Languages, Projects, Contact.

---

## 🧑‍💻 Installation & Usage

No dependencies need to be installed.

```bash
# Clone the repository
git clone https://github.com/TenKai231/perosonal_web-.git
cd perosonal_web-

# Run a local static server (Python 3)
python3 -m http.server 8000
# open http://localhost:8000

# Alternative if available
npx serve .
```

Or simply open `index.html` in a browser (a local server is recommended so video and assets load consistently).

---

## 🚀 Deployment

Pushing to the `main` branch triggers `.github/workflows/jekyll-gh-pages.yml`, which builds the source into `_site` using GitHub Pages actions and deploys it.

- **Build locally:** not applicable — no local build step.
- **Lint / Test:** not available — no linter or test runner configured. Manual smoke test: run the local server, check anchor navigation, mobile menu, typing animation, assets, CV download, and contact form.

---

## 📝 Notes & Known Placeholders

- `Machine Learning Pipelines` project has no date or repository link yet; `images/project_ml.png` is not available, so a styled placeholder icon is used.
- `Data Engineer` project link is still a placeholder (`#`).
- CV filename contains the existing typo `Rama_Ferdianyah_2026.pdf`; rename to `Rama_Ferdiansyah_2026.pdf` only after the updated CV file is available, and update both references in `index.html`.
- The Journal section and typography upgrade (Space Grotesk / Inter / JetBrains Mono) from the Nocturne redesign notes are not implemented yet.
