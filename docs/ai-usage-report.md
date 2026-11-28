# AI Usage Report — Assignment 4

## Tools Used & Use Cases
- **Claude (Anthropic), Claude Opus 5.5, via claude.ai**: one conversation (C01). It is the same conversation
  I used for Assignment 3, continued on 28 Nov 2026 for Assignment 4. I used it for:
  - **Planning:** comparing my Assignment 3 site with the Assignment 4 requirements and rubric, choosing what
    to improve, and choosing the guided tour as my innovation feature from several ideas.
  - **Code:** the HTML, CSS, and JavaScript for the guided tour, the Experience section, the Download CV
    button, the color-contrast and link changes, and two mobile layout fixes. Each change came with an
    explanation of how it works.
  - **Debugging:** finding that the page scrolled sideways on phones (`min-width: 0` on the hero text) and that
    the old accent color failed the contrast check.
  - **CV:** turning my ENGL 214 résumé into a general one-page CV. I told it what to remove (the objective,
    the employer targeting, and a hypothetical internship) and gave it my correct dates and GPA.
  - **Review:** testing my pushed code on desktop and mobile sizes.
  - **Documentation:** first drafts of `README.md`, `docs/technical-documentation.md`, and this report.
  - **Presentation:** the four presentation slides (`presentation/slides.pdf`) and a talking script.

No other AI tools were used in this assignment. I recorded and narrated the demo video myself, with no AI
voice-over or AI video editing. Claude only converted the finished recording from .mov to .mp4 to fit
GitHub's file size limit (A07).

## Carried Over from Earlier Assignments
This assignment starts from my Assignment 3 portfolio. The AI use for that work was declared in the
Assignment 1, 2, and 3 reports and is not repeated here.

## AI Usage Log

| ID | Tool (model) | Date | Purpose | Files affected | What you changed and how you verified it |
|----|--------------|------|---------|----------------|------------------------------------------|
| C01 | Claude (Claude Opus 5.5) | 2026-11-28 | Planning against the rubric; code for the guided tour, Experience section, CV button, accessibility and mobile fixes; general CV; review; documentation drafts; slides and script | `index.html`, `css/styles.css`, `js/script.js`, `assets/docs/`, `README.md`, `docs/technical-documentation.md`, `docs/ai-usage-report.md`, `presentation/slides.pdf` | I rejected the first two sets of feature ideas and picked the guided tour. I added each change to my files one step at a time, formatted every file myself, and committed each feature separately. I tested the tour (all 7 steps, Back, Skip, replay, keyboard, and that it does not restart after a reload), the CV download, the Experience layout, dark mode, and the phone layout before pushing. |
| A01 | Claude (Claude Opus 5.5) | 2026-11-28 | General one-page CV (PDF) based on my ENGL 214 résumé | `assets/docs/Norah_Aljammaz_CV.pdf` | Gave the correct dates (2024–2028), GPA, and email, asked for the internship, objective, and employer targeting to be removed and the phone number left out, and checked every line is true. |
| A02 | Claude (Claude Opus 5.5) | 2026-11-28 | First draft of `README.md` | `README.md` | Checked it against my site and edited it. |
| A03 | Claude (Claude Opus 5.5) | 2026-11-28 | First draft of `docs/technical-documentation.md` | `docs/technical-documentation.md` | Checked every function name, color value, and behavior against my code. |
| A04 | Claude (Claude Opus 5.5) | 2026-11-28 | First draft of this report | `docs/ai-usage-report.md` | Checked the log against the conversation and my commits. |
| A05 | Claude (Claude Opus 5.5) | 2026-11-28 | Presentation slides (4 slides, PDF) | `presentation/slides.pdf` | Checked each slide against my site and the presentation structure in the assignment. |
| A06 | Claude (Claude Opus 5.5) | 2026-11-28 | Talking script for the video | None (used for recording only) | Practised it and said it in my own words while recording the demo. |
| A07 | Claude (Claude Opus 5.5) | 2026-11-28 | Converted my screen recording from .mov to .mp4 and reduced its size to fit GitHub's 100 MB limit | `presentation/demo-video.mp4` | No content was changed. I watched the converted video to check it plays fully with clear picture and sound. |

## Benefits & Challenges
**Benefits:**
- Comparing my site with the rubric showed what was missing for a "finished product": no Experience
  section, no way to get my CV, and an accessibility score of 55.
- The explanations (for example, why a huge `box-shadow` can create a spotlight, and why grid items need
  `min-width: 0` to shrink) helped me understand problems I would not have found by myself.
- Automated testing on a phone-sized screen found a sideways-scrolling bug that had been in the site since
  Assignment 3.

**Challenges:**
- **Ideas that did not fit:** the first suggestions for the innovation feature (an Arabic toggle, a project
  timeline, a recruiter mode, case-study pages, and others) did not feel like me, so I asked for more ideas
  before choosing the guided tour.
- **A CV built for a hypothetical job:** my ENGL 214 résumé targeted BCG and included an internship I have not
  done, so it could not go on a real website as it was. It had to be rewritten as a general CV with only true
  information.
- **Formatting:** pasted code and VS Code's formatter wrapped some lines differently from the original, so I
  re-formatted every file before committing.
- **Order of changes:** some changes depended on others (for example, the tour highlights the Experience
  section and the CV button), so they had to be added in the right order.

## Learning Outcomes
- How to build a step-by-step tour from a data list, and why filtering out hidden elements first makes it
  robust.
- How `box-shadow`, `z-index`, and `scroll-margin-top` work together to spotlight an element under a sticky
  header.
- What the WCAG contrast ratio is, how a color that looks fine can still fail it, and how to fix it without
  changing the design.
- Why CSS Grid items can overflow on small screens and how `min-width: 0` fixes it.
- How the `download` attribute works for files such as a CV.
- How to plan a short technical presentation around a live demo.

## Responsible Use & Modifications
- I chose which features to build and rejected ideas that did not fit me.
- I added every change to my own files step by step, formatted the code, and tested each feature in the
  browser on desktop and mobile sizes before committing. I can explain how each feature works.
- Every fact in the CV, the Experience section, and the introduction is true. Hypothetical content from my
  ENGL 214 assignment was removed.
- Commits with AI-assisted code end with `Assisted-by: Claude (Claude Opus 5.5)`. My own formatting commits
  have no AI credit.
- The full conversation (C01) and the AI-generated files before my edits (A01–A07) are in the AI Evidence ZIP
  submitted on Blackboard (`202449720-NorahAljammaz-assignment4-ai-evidence.zip`). They are not committed to
  this repository.

## AI Usage Declaration
I declare that this report and the attached evidence document all of my AI use in this assignment, with
complete and unedited conversations, and that I understand and can explain all the code I submitted. I
understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM
regulations.

- **Name:** Norah Aljammaz
- **ID:** 202449720
- **Date:** 28 Nov 2026
