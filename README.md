# 📚 IIIT Una Previous Year Papers (PYPs)
 
A free, open, student-maintained archive of **mid-sem and end-sem question papers** from IIIT Una, sorted by subjects in the two semesters of a particular year .
 
> **The goal:** every student, in every batch, should always be able to find needed previous year papers in one place. Seniors add what they have, juniors keep adding as they give exams, and the archive keeps growing year after year.
 
**This is not an official college website.** It is a student-run effort. Everything here was collected and arranged by students, and it is never going to be perfect or complete. Please help us make it better.
 
---
 
## 🔎 How to find a paper
 
```
Year  →  Subject folder  →  PDF
```
 
Example: for Basic Electrical and Electronics Engineering in 1st year, open `1st Yr` → `BEEE` → `BEEE.pdf`.
 
Click any PDF on GitHub and it opens right in the browser, with no download needed.
 
### How each PDF is arranged
 
Each subject currently has **one combined PDF**:
 
```
┌───────────────────────────────┐
│  Page 1 onwards → MID SEM     │
│  papers                       │
├───────────────────────────────┤
│  Later pages  → END SEM       │
│  papers                       │
└───────────────────────────────┘
```
 
Mid-sem papers come first and end-sem papers follow. The papers were collected and combined by hand, so years may not always be labelled on the pages.
 
---
 
## ✅ What is available right now
 
| Year | Subjects | Status |
|---|---|---|
| **1st Yr** | BEEE, Bio, C-Prog, Chemistry, Communication Skills, Comp-Workshop, DSA, EVS, Maths-1, Maths-2, Physics, UHV-1, UHV-2 | ✅ Full year |
| **2nd Yr** | CO, DAA, DCS, Discrete Structures, Intro to Crypto, OOP, OS | 🟡 First semester only |
| **3rd Yr** | none yet | ❌ Needs help |
| **4th Yr** | none yet | ❌ Needs help |
 
These are **all the PYPs one student could collect**. Some subjects may be missing papers, and some years are not covered at all. If you have anything that is not here, please add it.
 
---
 
## 🙋 How you can help
 
### Seniors
 
You already know how GitHub works, so please add the papers you still have. One old paper dumped from your phone gallery could help many juniors.   
 
### Juniors
 
Every time you give a mid-sem or end-sem, add the paper afterwards. If every batch does this, the archive stays complete forever.
 
 
### Everyone
 
Even small help counts, and we are grateful for all of it:
 
| Effort | Ways to help |
|---|---|
| 🟢 **Tiny** | Fix a typo or a wrong filename • Point out a missing paper by opening an Issue • Improve this README |
| 🟡 **Small** | Add a paper you have • Compress a large PDF • Rotate or straighten a crooked scan • Add the year to a paper that is unlabelled |
| 🔴 **Bigger** | Split combined PDFs into separate `Mid` and `End` files • Reorganise folders (for example, add branch-wise folders for later years) • Make a table of which papers exist for which year • Review other people's pull requests • Adding Unit Test Folder and PDF   |
 
If you want to reorganise the repo, you are welcome to. Open a pull request and explain what you changed.
 
---
 
## ➕ How to add a paper
 
### Naming new files
 
Please **do not edit the existing combined PDFs**. First Check if the Paper already Exists , If no then Add a new file next to Existing PDFs in the subject folder:
 
```
1st Yr/BEEE/
├── BEEE.pdf          ← existing combined file (leave as is)
├── 23Sep2026-Mid.pdf      ← your new file
└── 24Sep2026-End.pdf      ← your new file
```
 
| Rule | Example |
|---|---|
| Format `DateYEAR-Mid.pdf` or `DateYEAR-End.pdf` | `Date2026-Mid.pdf` |
| Makeup or backlog exam | `Date2026-End-Back.pdf` |
| No spaces in names, use hyphens | `Date2026-Mid.pdf` not `Date 2026 Mid .pdf` |
| One exam per file | Do not combine several exams |
Please do mention date as multiple branches may have same subjects but in different semesters. 
### The easy way (no coding needed)
 
1. Sign in to GitHub and open this repo.
2. Go to the subject folder where the paper belongs.
3. Click **Add file → Upload files** and drop in your PDF.
4. GitHub will ask to create a **fork** or **branch** for you. Accept it.
5. Click **Propose changes → Create pull request**.
6. A maintainer checks it and approves, and your paper is live.
 
```mermaid
flowchart LR
    A[Get a paper] --> B[Upload on GitHub]
    B --> C[Open a pull request]
    C --> D[Maintainer reviews]
    D --> E[Paper is live for everyone]
```
 
### Before you submit, a quick Ideal checklist
 
- [ ] You are not adding a pre-existing paper
- [ ] There is a Single Paper in a Single PDF (for avoiding future multiple uploads by any other user)
- [ ] It is in the right year and subject folder
- [ ] The filename follows the pattern above
- [ ] Compress the File (and under about 5 MB if possible)
- [ ] Check if the scan is readable 
 
---
 
## 🤔 Why GitHub?
 
| Reason | What it means for us |
|---|---|
| **Free, forever** | No payment, no expiry, no storage worries at this size |
| **Anyone can contribute safely** | People propose changes with pull requests, and a maintainer approves them. Nobody can accidentally delete the archive |
| **Full history** | Every change is recorded and can be undone if something goes wrong |
| **PDFs open in the browser** | No downloading or unzipping just to look at a paper |
| **Not tied to one person** | The repo lives in an **organization**, not a personal account, so ownership can be handed to the next batch |
| **Same tool used in real jobs** | Contributing here is also a first taste of how open-source and team work happens |
 
A shared Google Drive link is easy to start, but it is hard to review contributions, easy to break by mistake, and usually dies when the owner graduates.
 
---
 
## 🔁 How will this keep going?
 
This only works if every batch keeps it alive, so here is the plan:
 
```
Seniors add what they have  →  Juniors use it and add their own papers
            ↑                                    │
            └──── new owners join from each batch ┘
```
 
- **Every batch adds its own papers** after each exam.
- **Owners are handed down.** When maintainers graduate, they add juniors as owners of the organization before leaving.
- **More than one maintainer.** The repo never depends on a single person.
- **Small contributions count.** Nobody needs to be an expert to help.
 
---
 
## 🆕 "I have never used GitHub. Can I still contribute?"
 
Yes! GitHub looks confusing for the first ten minutes, and then it makes sense. Seniors already know it, so this is mostly for freshers.
 
**Use an AI tool to guide you.** Claude, ChatGPT, Gemini, or similar tools can walk you through it step by step, answer your questions, and explain any error you hit. You can try a prompt like this:
 
> *"I'm a first-year student and I've never used GitHub. I want to add a PDF of a question paper to an open-source repo through a pull request in the browser. Guide me step by step."*
 
If you get stuck on a screen, take a screenshot and ask the AI what to click next.
 
It is worth learning. Almost every tech job and internship expects you to know GitHub, so every paper you add here is also practice for your own career.
 
---
 
## 💬 Questions, missing papers, suggestions
 
Open an **Issue** (the Issues tab above) for anything like:
 
- "Maths-2 26 Dec 2025 End-sem is missing."
- "This PDF is upside down."
- "We should organise 3rd year branch-wise."
 
---
 
## 🙏 Thank you
 
To everyone who adds a paper, fixes a name, rotates a scan, or reviews a pull request: thank you. Even the smallest contribution saves someone a lot of searching during exam week.
 
*Started by a student of IIIT Una and kept alive by everyone who uses it.*
 
