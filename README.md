# Agent Browser Skills - Split Version

Split version of [agent-browser dogfood](https://github.com/vercel-labs/agent-browser/tree/main/skills/dogfood) skill — separated into frontend QA and backend DevOps focus.

## Skills

- **frontend-qa.md** — Frontend web application testing (bugs, UX, accessibility, responsive design, performance)
- **backend-devops.md** — Backend infrastructure monitoring (API health, CI/CD, database, deployments)

## Usage

Both skills use [agent-browser](https://github.com/vercel-labs/agent-browser) automation.

### Frontend QA

```bash
agent-browser --skill frontend https://your-app.com
```

Tests:
- Visual issues (layout, alignment, colors)
- Functional issues (broken links, forms, buttons)
- UX issues (navigation, loading states)
- Responsive design (mobile, tablet, desktop)
- Accessibility (keyboard nav, screen readers, contrast)
- Performance (load time, jank, CLS)

### Backend DevOps

```bash
agent-browser --skill devops https://api.your-app.com
```

Tests:
- API health endpoints
- Database connectivity
- CI/CD pipeline status
- Deployment health
- SSL certificates
- DNS resolution
- Response times
- Log aggregation

## Installation

```bash
# Clone this repo
git clone https://github.com/jmanhype/devops-skills-split.git

# Install agent-browser
npm install -g agent-browser
```

---

Split for clear separation between frontend and DevOps concerns.
