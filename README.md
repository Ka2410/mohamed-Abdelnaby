<p align="center">
  <img src="docs/readme-banner.svg" width="100%" alt="Mohamed Abdelnaby video portfolio banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=DM+Mono&weight=600&size=18&duration=2600&pause=900&color=168DA8&center=true&vCenter=true&width=780&lines=Videography+%26+Editing;Brand+films%2C+ads%2C+and+short-form+content;From+first+frame+to+final+cut" alt="Animated video portfolio tagline" />
</p>

<p align="center">
  <img src="assets/figure-profile.png" width="220" alt="Mohamed Abdelnaby profile visual" />
</p>

<p align="center">
  <a href="https://github.com/Ka2410/mohamed-Abdelnaby/actions"><img src="https://img.shields.io/badge/Static%20Checks-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="Quality workflow" /></a>
  <a href="https://github.com/Ka2410/mohamed-Abdelnaby"><img src="https://img.shields.io/badge/Source-Repository-171717?style=for-the-badge&logo=github&logoColor=white" alt="Source repository" /></a>
</p>

## 🎬 The Portfolio

A bilingual-ready, single-page portfolio for **Mohamed Abdelnaby**, presenting video production, editing, brand films, advertising work, and selected creative projects.

The design is intentionally visual: the work itself leads, while concise copy and clear navigation provide context.

## 🖼️ Selected Visuals

<p align="center">
  <img src="assets/projects/al-halabi-shawarma.jpg" width="31%" alt="Al Halabi food brand visual" />
  <img src="assets/projects/power-111-promo.jpg" width="31%" alt="Power 111 promotional visual" />
  <img src="assets/projects/scorpio-streetwear-ad.jpg" width="31%" alt="Scorpio streetwear campaign visual" />
</p>

<details>
  <summary><strong>More creative work</strong></summary>
  <p align="center">
    <img src="assets/projects/brand-makers-reel.jpg" width="31%" alt="Brand Makers reel visual" />
    <img src="assets/projects/koko-opening-soon.jpg" width="31%" alt="Koko opening campaign visual" />
    <img src="assets/projects/asg-chillout-promo.jpg" width="31%" alt="ASG Chillout promo visual" />
  </p>
</details>

## 🧱 Current Implementation

- Single-page experience with multiple in-page views.
- English and Arabic language direction support.
- Project gallery with video and poster assets.
- Responsive layout for desktop and mobile.
- Manrope, DM Mono, and IBM Plex Sans Arabic typography.
- Inline HTML, CSS, and JavaScript currently live in `index.html`.

## 🔀 How the Site Works

```mermaid
flowchart LR
    A[Visitor] --> B[Single-page shell]
    B --> C[Navigation and language state]
    B --> D[Project gallery]
    D --> E[Poster / video media]
    B --> F[Contact route]
```

## ▶️ Run Locally

The project is static and does not require npm for a basic preview.

```bash
python -m http.server 8080
```

Open http://localhost:8080. Keep the complete `assets/` directory alongside the page when previewing or deploying.

## 🎥 Media Performance Notes

- Keep a poster image available for every video.
- Use efficient encoding and mobile-friendly dimensions.
- Avoid downloading every video immediately at page load.
- Test playback on mobile networks and browsers that restrict autoplay.
- Preserve captions or descriptive context for important work.

## © Credits & Usage

Keep client ownership, contributor credits, music licenses, footage rights, and asset permissions accurate. Do not redistribute private client deliverables or licensed media without permission.

<p align="center"><sub>Every cut should carry a clear idea.</sub></p>
