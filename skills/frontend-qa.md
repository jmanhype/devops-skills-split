---
name: frontend-qa
description: Systematically test frontend web applications for bugs, UX issues, accessibility problems, and performance issues. Focuses on user-facing quality.
allowed-tools: Bash(agent-browser:*)
---

# Frontend QA

Systematically test a frontend web application to find bugs, UX issues, accessibility problems, and performance issues.

## Setup

| Parameter | Default | Example override |
|-----------|---------|-----------------|
| **Target URL** | _(required)_ | `https://example.com` |
| **Session name** | Slugified domain | `--session my-frontend-session` |
| **Output directory** | `./frontend-qa-output/` | `--output /tmp/qa` |
| **Viewport sizes** | Desktop, Tablet, Mobile | `--viewport mobile` |
| **Dark mode test** | Auto-toggle | `--dark-mode` |

## Workflow

### 1. Initialize

```bash
mkdir -p {OUTPUT_DIR}/screenshots {OUTPUT_DIR}/videos
```

### 2. Authenticate

```bash
agent-browser --session {SESSION} wait --load networkidle
agent-browser --session {SESSION} snapshot -i
```

### 3. Viewport Testing

```bash
# Desktop (1920x1080)
agent-browser --session {SESSION} viewport 1920 1080
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/viewport-desktop.png

# Tablet (768x1024)
agent-browser --session {SESSION} viewport 768 1024
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/viewport-tablet.png

# Mobile (375x667)
agent-browser --session {SESSION} viewport 375 667
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/viewport-mobile.png
```

### 4. Explore & Test

**Test each page:**
- Navigation links work
- Buttons, forms, dropdowns
- Responsive layout
- Dark mode toggle
- Console for errors

```bash
agent-browser --session {SESSION} snapshot -i
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/{page-name}.png
agent-browser --session {SESSION} errors
agent-browser --session {SESSION} console
```

### 5. Document Issues

**Severity levels:** critical, high, medium, low

**Categories:** visual, functional, ux, responsive, a11y, performance

For interactive issues, record repro video:

```bash
agent-browser --session {SESSION} record start {OUTPUT_DIR}/videos/issue-{NNN}-repro.webm
# Walk through steps
sleep 1
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/issue-{NNN}-step-1.png
# ... continue until issue manifests
agent-browser --session {SESSION} record stop
```

For static issues, single screenshot:

```bash
agent-browser --session {SESSION} screenshot --annotate {OUTPUT_DIR}/screenshots/issue-{NNN}.png
```

### 6. Wrap Up

```bash
agent-browser --session {SESSION} close
```

## Guidelines

- Test like a real user
- Test all viewports (desktop, tablet, mobile)
- Check accessibility (keyboard nav, contrast)
- Capture full repro for interactive issues
- Document issues incrementally
- Never read source code
