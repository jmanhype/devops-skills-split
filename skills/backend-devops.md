---
name: backend-devops
description: Monitor backend infrastructure, API health, CI/CD pipelines, database connectivity, and perform operational checks. Focuses on server-side and infrastructure concerns.
allowed-tools: Bash(agent-browser:*), Bash(npx agent-browser:*)
---

# Backend DevOps

Monitor backend infrastructure, API health, CI/CD pipelines, database connectivity, and perform operational checks.

## Setup

| Parameter | Default | Example override |
|-----------|---------|-----------------|
| **Target URL** | _(required)_ | `https://api.example.com` |
| **Session name** | Slugified domain | `--session devops-session` |
| **Output directory** | `./devops-output/` | `--output /tmp/devops` |
| **GitHub repo** | None | `--repo owner/repo` |
| **Environment** | Production | `--env staging` |

## Workflow

### 1. Initialize

```bash
mkdir -p {OUTPUT_DIR}/screenshots
```

Start session:

```bash
agent-browser --session {SESSION} open {TARGET_URL}
```

### 2. Health Checks

**API Health:**

```bash
curl -f {TARGET_URL}/api/health
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/api-health.png
```

**Database Connectivity:**

```bash
# PostgreSQL
curl -f {TARGET_URL}/api/db/ping
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/db-health.png
```

**CDN/Assets:**

```bash
curl -I https://cdn.example.com/static/file.js
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/cdn-status.png
```

### 3. Monitor CI/CD

**GitHub Actions:**

```bash
gh run list --limit 5 --repo {REPO}
agent-browser --session {SESSION} open https://github.com/{REPO}/actions
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/github-actions.png
```

**Vercel Deployments:**

```bash
vercel ls
vercel inspect
agent-browser --session {SESSION} open https://vercel.com/{PROJECT}/deployments
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/vercel-deployments.png
```

### 4. Check Logs

**Application logs:**

```bash
vercel logs --limit 50
agent-browser --session {SESSION} console
```

**Monitoring dashboards:**

```bash
agent-browser --session {SESSION} open https://sentry.example.com
agent-browser --session {SESSION} open https://datadoghq.com
```

### 5. Verify Deployments

```bash
curl -I {PRODUCTION_URL}
curl -f {PRODUCTION_URL}/api/health
curl -f {PRODUCTION_URL}/api/status
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/prod-health.png
```

### 6. Document Issues

Create devops report:

| Field | Value |
|-------|-------|
| **Date** | {DATE} |
| **App URL** | {URL} |
| **Environment** | {ENV} |

**Issues:**

### ISSUE-001: {Title}

| Field | Value |
|-------|-------|
| **Severity** | critical / high / medium / low |
| **Category** | infrastructure / api / database / deployment |
| **URL** | {endpoint} |
| **Evidence** | Screenshot path |

**Description**
{What's wrong, expected vs actual}

**Evidence**
![Evidence](screenshots/issue-001.png)

---

### 7. Wrap Up

```bash
agent-browser --session {SESSION} close
```

## Guidelines

- Check infrastructure first before frontend
- Automate monitoring where possible
- Document health check results
- Verify SSL certificates and DNS
- Monitor response times and latency
- Check logs before escalating
- Verify rollback procedures
