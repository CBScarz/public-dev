# 🤖 AI Dev Team — GitHub Copilot Custom Agents

A coordinated 5-agent AI development team powered by GitHub Copilot custom agents, running in VS Code.

## 👥 The Team

| Agent | File | Role |
|---|---|---|
| 👔 Project Manager | `pm-agent.agent.md` | Plans tasks, coordinates all agents via handoffs |
| 🎨 UI/UX Designer | `uiux-agent.agent.md` | Design specs, wireframes, accessibility |
| 🔧 Backend Dev | `backend-agent.agent.md` | APIs, database, auth, server logic |
| 💻 Frontend Dev | `frontend-agent.agent.md` | React/TypeScript UI, API integration |
| 🔒 Security Analyst | `security-agent.agent.md` | OWASP audits, secrets detection, CVE scanning |

---

## 🚀 Setup Guide

### Step 1 — Prerequisites

- [ ] VS Code installed ([download](https://code.visualstudio.com))
- [ ] GitHub Copilot subscription (Pro, Pro+, Business, or Enterprise)
- [ ] GitHub Copilot extension installed in VS Code

### Step 2 — Install the GitHub Copilot Extension

1. Open VS Code
2. Press `Ctrl+Shift+X` to open Extensions
3. Search **"GitHub Copilot"**
4. Install both:
   - **GitHub Copilot**
   - **GitHub Copilot Chat**
5. Sign in with your GitHub account when prompted

### Step 3 — Enable Agents in VS Code

1. Open Settings: `Ctrl+,`
2. Search: `chat.agent.enabled`
3. Set it to ✅ **true**

### Step 4 — Clone This Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
code .
```

### Step 5 — Reload VS Code Window

Press `Ctrl+Shift+P` → type **Developer: Reload Window** → press Enter

All 5 agents will now appear in the Copilot Chat agent picker.

---

## 🎯 How to Use

### Starting a New Task

1. Open Copilot Chat: `Ctrl+Alt+I`
2. Click the **agent dropdown** at the bottom of the chat panel
3. Select **👔 Project Manager**
4. Describe what you want to build:

```
I want to build a user authentication system with login, 
registration, and password reset via email.
```

### The Coordination Flow

The PM agent will plan the work and give you **handoff buttons** to delegate:

```
You → 👔 PM Agent
        ↓ [🎨 Hand off to UI/UX]
           → 🎨 UI/UX Agent (design-specs.md)
              ↓ [💻 Send specs to Frontend]
        ↓ [🔧 Hand off to Backend Dev]
           → 🔧 Backend Agent (API + DB)
              ↓ [💻 Notify Frontend — API ready]
                 → 💻 Frontend Agent (components)
                    ↓ [🔒 Request security check]
        ↓ [🔒 Hand off to Security]
           → 🔒 Security Agent (audit report)
              ↓ [📋 Report to PM]
                    → 👔 PM Agent (final summary)
```

### Switching Between Agents

- Click the **agent dropdown** at the bottom of the Copilot Chat panel
- Each agent is listed by name
- You can also use **Agent Sessions** (sidebar) to run multiple agents in parallel

---

## 📁 Output Files

After a complete workflow, you'll find:

| File | Created By |
|---|---|
| `plans/<task>-plan.md` | Project Manager |
| `plans/<task>-status.md` | Project Manager |
| `docs/design-specs.md` | UI/UX Designer |
| `docs/api.md` | Backend Developer |
| `reports/security-report.md` | Security Analyst |

---

## 💡 Tips

- **Always start with the PM agent** — it creates the plan that all other agents read
- **Use handoff buttons** — they pre-fill the next agent with exactly the right context
- **Check `plans/` folder** — the PM saves structured status files there
- **Each agent knows its boundaries** — they won't touch files outside their domain
- Run `Ctrl+Shift+P` → **Developer: Reload Window** any time after editing `.agent.md` files

---

## 🔧 Customizing Agents

Edit any `.agent.md` file in `.github/agents/` to:
- Change the AI model (`model:` field)
- Add or remove tools (`tools:` field)
- Update handoff prompts
- Adjust agent instructions in the Markdown body

Reload the VS Code window after any changes.
