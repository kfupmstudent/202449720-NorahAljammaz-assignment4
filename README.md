# 202449720-NorahAljammaz-assignment4
# Norah Aljammaz — Personal Portfolio

**Live site:** https://kfupmstudent.github.io/202449720-NorahAljammaz-assignment4/

## Project Description
This is my personal portfolio: a responsive, single-page web application that introduces who I am, what I
have built, and how to reach me. I am a software engineering student at KFUPM with a strong interest in
consulting, so the site shows both sides of my work: my software and design projects, and my leadership and
consulting experience.

It is the final version of the portfolio I built across the SWE 363 (Web Engineering) assignments. It is
built with plain HTML, CSS, and JavaScript (no framework), loads live data from the GitHub API, remembers
visitor preferences, and works on desktop, tablet, and mobile.

**Sections:**
- **About:** introduction, Download CV button, and a visitor panel that personalizes the page
- **Experience:** 180 Degrees Consulting, Boston Consulting Group (Jeel Tamouh), KFUPM TechHub, and my degree
- **Projects:** five projects with filters, live search, and sorting
- **GitHub Repositories:** my latest public repositories, loaded live from GitHub
- **Skills:** technical and professional skills
- **Contact:** a validated contact form plus direct contact links

## Features

### New in Assignment 4
| Feature | What it does |
|---|---|
| **Guided tour** | On a visitor's first visit, a 7-step tour spotlights each part of the site. It can be skipped, replayed with the **?** button, and controlled with the arrow keys and Esc. |
| **Experience section** | My consulting, leadership, and education highlights as cards. |
| **Download CV** | Downloads my one-page CV as a PDF. |
| **Personal introduction** | A rewritten introduction and a skills list that match my real background. |
| **Accessibility** | Darker accent colors that meet the WCAG contrast ratio in light and dark mode, and underlined links. |
| **Mobile fixes** | No sideways scrolling on phones, and a tidier mobile header. |

### From earlier assignments
- Project filter (Web / Design / Management), live search, and sort (newest, oldest, A–Z)
- GitHub repositories with loading, error (**Try again**), and empty states
- Saved visitor name and "What brings you here?" picker with a different message for each choice
- Contact form validation with a message under each field
- Dark / light theme, saved between visits
- Time-on-site timer, time-of-day greeting, scroll fade-in (off for reduced-motion users)
- WebP images, lazy loading, and a Performance score of 100 on PageSpeed Insights

## Folder Structure
```
202449720-NorahAljammaz-assignment4/
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   ├── images/          (WebP images and the favicon)
│   └── docs/            (Norah_Aljammaz_CV.pdf)
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
└── .gitignore
```

## Setup Instructions (Run Locally)
No installation, build tools, accounts, or API keys are needed.

1. **Download the code.** Either clone it:
   ```bash
   git clone https://github.com/kfupmstudent/202449720-NorahAljammaz-assignment4.git
   ```
   or click **Code → Download ZIP** on GitHub and unzip it.
2. **Open the folder** `202449720-NorahAljammaz-assignment4`.
3. **Double-click `index.html`.** It opens in your default browser.
   - **Optional:** in VS Code, install the **Live Server** extension, right-click `index.html`, and choose
     **Open with Live Server** so the page reloads automatically when you edit a file.

**Notes**
- An internet connection is only needed for the GitHub Repositories section. Offline, it shows a friendly
  message with a **Try again** button, and the rest of the site works.
- To see the guided tour again as a new visitor, or to reset your saved name, visitor type, and theme, open
  the browser's developer tools → **Application** → **Local Storage** and delete the entries, or use a
  private window.

## User Guide
| I want to… | How |
|---|---|
| Get a quick overview | Follow the guided tour, or click **?** at the top right to replay it |
| Personalize the page | Enter your name and choose what brings you here in the About section |
| Find a project | Use the **Web / Design / Management** buttons, the search box, or the sort menu |
| Read a full description | Click **Read more** on a project card |
| Get my CV | Click **Download CV** in the About section |
| Switch to dark mode | Click the moon / sun button at the top right |
| Contact me | Fill in the contact form (every field is checked) or use the email and LinkedIn links |

## Presentation
- **Slides:** [`presentation/slides.pdf`](presentation/slides.pdf)
- **Demo video:** [`presentation/demo-video.mp4`](presentation/demo-video.mp4)

## AI Use Summary
I used **Claude (Claude Opus 5.5)** as a guide and code assistant: planning the work against the assignment
requirements, providing the code for the guided tour, experience section, CV button, and accessibility and
mobile fixes, creating a general version of my CV, reviewing my pushed code, drafting this documentation,
and creating the presentation slides and a talking script.

I added each change to my own files step by step, formatted the code, tested every feature in the browser,
and committed each feature separately. Commits with AI-assisted code end with
`Assisted-by: Claude (Claude Opus 5.5)`. I recorded and narrated the demo video myself. Full details are in
[`docs/ai-usage-report.md`](docs/ai-usage-report.md).
