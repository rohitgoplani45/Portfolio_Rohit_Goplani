<div align="center">

# ✦ Rohit Goplani — Developer Portfolio

**Frontend Developer & AI Enthusiast · CSE '27 · Medicaps University, Indore**

[![Live Portfolio](https://img.shields.io/badge/🌐_Live_Portfolio-Visit_Now-BBFF45?style=for-the-badge&labelColor=0A0A0D)](https://rohitgoplani45.github.io/portfolio)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rohit-goplani-6522382a9/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rohitgoplani45)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rohitgoplani510@gmail.com)

</div>

---

## 🧑‍💻 About This Repository

This is the source code of my **personal developer portfolio website** — a modern, fully responsive, single-page portfolio built with pure HTML, CSS, and JavaScript (no frameworks). It showcases my skills, projects, certifications, internship experience, and education in a clean, recruiter-friendly design.

> **Design Philosophy:** Premium dark UI · Lime-green accent system · Scroll-reveal animations · Mobile-first responsive · Zero dependencies

---

## ✨ Features

- ⚡ **Pure HTML/CSS/JS** — zero build tools, zero npm, instant deploy
- 📱 **Fully Responsive** — mobile, tablet, laptop, and large desktop
- 🎬 **Smooth Animations** — scroll reveal, fade-in, hover interactions
- 🖼 **Project Carousels** — image slider with dots and prev/next navigation
- 🌐 **Embedded Profile Photo** — base64 encoded, no external image hosting needed
- 🎨 **Premium Dark Theme** — CSS custom properties for consistent design tokens
- ♿ **Accessible** — semantic HTML, ARIA labels, keyboard-friendly nav
- 🚀 **GitHub Pages Ready** — deploy in one click

---

## 🗂 Repository Structure

```
rohit-portfolio/
│
├── index.html              # Main portfolio (single file, self-contained)
├── assets/
│   ├── resume.pdf          # Your resume PDF (link from Download button)
│   └── screenshots/        # Project screenshots for carousels
│       ├── netflix-1.png
│       ├── netflix-2.png
│       ├── academy-1.png
│       └── academy-2.png
│
└── README.md               # This file
```

> 💡 The portfolio is a single self-contained `index.html` — the `assets/` folder is optional but recommended for keeping screenshots and resume organized.

---

## 🛠 Tech Stack

| Category | Technologies |
|---|---|
| **Markup** | HTML5 |
| **Styling** | CSS3, CSS Variables, CSS Grid, Flexbox |
| **Interactivity** | Vanilla JavaScript (ES6+) |
| **Fonts** | Google Fonts — Syne, DM Sans |
| **Icons** | Inline SVGs (no icon library dependency) |
| **Hosting** | GitHub Pages |

---

## 📌 Sections

| Section | Description |
|---|---|
| 🏠 **Hero** | Name, tagline, profile photo, social links, location, resume download |
| 🔧 **Skills** | Categorized tech stack with icons and hover animations |
| 💼 **Experience** | In-house internship details with role, duration, and contributions |
| 🚀 **Projects** | Live project cards with carousel screenshots and links |
| 🏅 **Certifications** | Google Cloud badges and bootcamp certificates |
| 🎓 **Education** | Academic timeline from Class X to B.Tech |
| 👤 **About** | Personal story and soft skills |
| 📬 **Contact** | Email and LinkedIn only |

---

## 🚀 Getting Started

### View Locally

```bash
# Clone the repository
git clone https://github.com/rohitgoplani45/portfolio.git

# Navigate into the folder
cd portfolio

# Open in browser (no server needed)
open index.html
# or on Windows:
start index.html
```

### Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your portfolio will be live at `https://yourusername.github.io/portfolio`

---

## 📸 Adding Project Screenshots

To replace the placeholder previews with real screenshots:

1. Add your images to `assets/screenshots/`
2. In `index.html`, find the carousel for your project:

```html
<!-- Replace this placeholder slide -->
<div class="carousel-slide">
  <div class="preview-netflix">...</div>
</div>

<!-- With a real screenshot -->
<div class="carousel-slide">
  <img src="assets/screenshots/netflix-1.png" alt="Netflix Clone Screenshot">
</div>
```

3. Add as many `.carousel-slide` elements as you have screenshots
4. Add matching `.dot` elements in the `.carousel-dots` div

---

## 📄 Adding Your Resume

1. Export your resume as `resume.pdf`
2. Place it in the `assets/` folder
3. In `index.html`, update the Download Resume button:

```html
<!-- Find this line -->
<a href="#" class="btn-resume" onclick="alert('...')">

<!-- Replace href with -->
<a href="assets/resume.pdf" download="Rohit_Goplani_Resume.pdf" class="btn-resume">
```

---

## 💼 Experience

### 🏢 In-House Internship *(Add your details here)*

> **Role:** [Your Role — e.g. Frontend Developer Intern]
> **Company:** [Company Name]
> **Duration:** [e.g. June 2025 – August 2025]
> **Type:** In-House / On-site

**Contributions:**
- [What you built or contributed to]
- [Technologies you worked with]
- [Impact or outcome]

---

## 🏅 Certifications

| Certificate | Issuer | Date |
|---|---|---|
| ☁ Prompt Design in Vertex AI | Google Cloud | Jul 2025 |
| ✦ Build Real-World AI Apps with Gemini & Imagen | Google Cloud | Jul 2025 |
| 🌐 The Art of Web Development 2024 | Futuristic Coding Academy | Jan 2024 |
| *(Add more here)* | | |

---

## 📊 GitHub Stats

<div align="center">

![Rohit's GitHub Stats](https://github-readme-stats.vercel.app/api?username=rohitgoplani45&show_icons=true&theme=dark&bg_color=0A0A0D&title_color=BBFF45&icon_color=BBFF45&text_color=EDEAE4&border_color=222228&hide_border=false)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=rohitgoplani45&layout=compact&theme=dark&bg_color=0A0A0D&title_color=BBFF45&text_color=EDEAE4&border_color=222228)

</div>

---

## 🔧 Customization

All design tokens are CSS custom properties in `:root` — easy to theme:

```css
:root {
  --accent: #BBFF45;    /* Primary accent — change this to retheme everything */
  --accent2: #4DD9F5;   /* Secondary accent */
  --bg: #0A0A0D;        /* Page background */
  --surface: #111115;   /* Card backgrounds */
  --text: #EDEAE4;      /* Primary text */
  --muted: #7A7875;     /* Secondary text */
}
```

---

## 📬 Contact

I'm open to internships, freelance projects, and collaborations.

- 📧 **Email:** [rohitgoplani510@gmail.com](mailto:rohitgoplani510@gmail.com)
- 💼 **LinkedIn:** [linkedin.com/in/rohit-goplani-6522382a9](https://www.linkedin.com/in/rohit-goplani-6522382a9/)
- 🐙 **GitHub:** [github.com/rohitgoplani45](https://github.com/rohitgoplani45)
- 📍 **Location:** Indore, Madhya Pradesh, India

---

## 📝 License

This portfolio is open source and available under the [MIT License](LICENSE).

Feel free to use it as a template — a credit or star ⭐ is appreciated but not required.

---

<div align="center">

**Made with 💚 by Rohit Goplani**

*If you found this helpful, please consider giving it a ⭐*

</div>
