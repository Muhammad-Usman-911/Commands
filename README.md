# GitHub & Developer Tools Cheat Sheet

A quick reference for handy tools that work by tweaking a GitHub URL (or visiting a site), and what each one is for.

| Tool | How to use | Purpose |
|------|-----------|---------|
| GitReverse | Replace `github.com` with `gitreverse.com` | Turn a repo into an AI prompt |
| GitDiagram | Replace `github.com` with `gitdiagram.com` | Turn a repo into an architecture diagram |
| GitHub Code (github.dev) | Press `.` on a repo page, or replace `github.com` with `github.dev` | Browse/edit a repo in a web VS Code |
| roadmap.sh | Visit https://roadmap.sh | Learning roadmaps for developer careers |

---
## UI Skill for cluade
`npx skills add https://github.com/pbakaus/impeccable --skill impeccable`
`npx skills add https://github.com/shadcn/improve --skill improve`
`npx skills add https://github.com/raphaelsalaja/skill --skill 12-principles-of-animation`
`npx skills add https://github.com/Dammyjay93/interface-design --skill interface-design`
`npx skills add https://github.com/nextlevelbuilder/ui-ux-pro-max-skill --skill ui-ux-pro-max`
`npx skills add https://github.com/anthropics/skills --skill frontend-design`
`npx skills add https://github.com/ibelick/skills --skill ui-skills-root`

Use Icon Skill as `https://icons8.com/icons` - `https://www.flaticon.com/`
---

## 1. GitReverse

**Purpose:** Reverse-engineer a public GitHub repository into a single, natural-language prompt that you could paste into an AI coding tool (Cursor, Claude Code, Codex, etc.) to recreate the project from scratch.

**How it works:** It reads the repo's metadata, its root file tree and the README through the GitHub API, then uses an LLM to write one short, conversational prompt.

**Usage:**

```text
https://github.com/owner/repo
        ↓ change the domain
https://gitreverse.com/owner/repo
```

You can also paste a GitHub URL or `owner/repo` into the home page at https://gitreverse.com.

**Good for:**
- Understanding what a project does at a glance
- Rebuilding a similar app with AI assistance
- Studying how a repo maps to a prompt

**Source:** https://github.com/filiksyos/gitreverse (open source, Next.js)

---

## 2. GitDiagram

**Purpose:** Instantly generate an interactive architecture diagram of any GitHub repository, so you can understand how its parts connect without reading every file.

**Usage:**

```text
https://github.com/owner/repo
        ↓ change the domain
https://gitdiagram.com/owner/repo
```

**Good for:**
- Onboarding to an unfamiliar codebase
- Understanding structure and data flow quickly
- Including a visual overview in docs

---

## 3. GitHub Code (github.dev)

**Purpose:** Open a lightweight, browser-based VS Code editor for any repository, with no cloning or local setup.

**Usage:**
- On any repo page, press the `.` (period) key, **or**
- Replace `github.com` with `github.dev` in the URL:

```text
https://github.dev/owner/repo
```

**Good for:**
- Quickly reading and searching a repo's code
- Making small edits and commits from the browser

**Note:** It's an editor only: you can't run code or a terminal there. For a full cloud dev environment, use GitHub Codespaces instead.

---

## 4. roadmap.sh

**Purpose:** A community-driven site with visual, step-by-step roadmaps that show what to learn, and in what order, for a given developer role or technology.

**Usage:** Go to https://roadmap.sh and pick a roadmap, for example:
- Frontend, Backend, Full Stack, DevOps
- Python, JavaScript, React, Node.js
- Data Science, AI, Cyber Security

**Good for:**
- Planning a learning path
- Finding gaps in your skills
- Preparing for a career change or interview

---

## Quick Summary

- **GitReverse**: *"What prompt would build this repo?"*
- **GitDiagram**: *"How is this repo structured?"*
- **github.dev**: *"Let me read or edit this repo in the browser."*
- **roadmap.sh**: *"What should I learn next?"*
