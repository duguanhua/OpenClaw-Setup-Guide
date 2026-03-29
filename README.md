# The Ultimate Windows OpenClaw Setup Guide

> **By Du, Guanhua**
>
> _The author assumes no liability for data leakage or security issues arising from the implementation of these steps._

This guide walks you through installing and configuring OpenClaw on Windows using Command Prompt (CMD). It uses Anthropic's Claude API as the model provider and covers security practices for handling your API key. You can choose another provider (like ChatGPT), but certain steps will slightly differ.

> **⚠️ NOTE:** OpenClaw's native Windows support is less stable than WSL2. This guide covers the native CMD path. If you encounter persistent issues, consider switching to WSL2 (see the [Appendix](#appendix--wsl2-alternative)).

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Step 1 — Install Node.js](#step-1--install-nodejs)
3. [Step 2 — Install Git (Optional but Recommended)](#step-2--install-git-optional-but-recommended)
4. [Step 3 — Install OpenClaw](#step-3--install-openclaw)
5. [Step 4 — Get Your Anthropic API Key](#step-4--get-your-anthropic-api-key)
6. [Step 5 — Set the API Key (Show & Hide for Security)](#step-5--set-the-api-key-show--hide-for-security)
7. [Step 6 — Run Onboarding](#step-6--run-onboarding)
8. [Step 7 — Configure the Default Model](#step-7--configure-the-default-model)
9. [Step 8 — Security Hardening](#step-8--security-hardening)
10. [Step 9 — Verify the Installation](#step-9--verify-the-installation)
11. [Step 10 — Launch and Use OpenClaw](#step-10--launch-and-use-openclaw)
12. [Managing Your API Key (Show / Hide / Rotate)](#managing-your-api-key-show--hide--rotate)
13. [Useful Commands Reference](#useful-commands-reference)
14. [Fix Problems](#fix-problems)
15. [Appendix — WSL2 Alternative](#appendix--wsl2-alternative)

---

## System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| Windows Version | Windows 10 (1809+) | Windows 11 |
| Node.js | v22.16 | v24 |
| RAM | 4 GB | 8 GB |
| CPU Cores | 2 | 4 |
| Disk Storage | ~500 MB | — |
| Internet | Stable connection | — |
| Anthropic Account | Billing enabled | — |

---

## Step 1 — Install Node.js

OpenClaw requires Node.js **v22.16 or newer** (Node 24 recommended).

### Option A: Using `winget` _(recommended, requires Windows 10 1709+)_

Open CMD as Administrator and run:

```cmd
winget install OpenJS.NodeJS.LTS
```

### Option B: Using Chocolatey

```cmd
choco install nodejs-lts
```

### Option C: Manual Installer

Download the Windows `.msi` installer from [https://nodejs.org/](https://nodejs.org/). Run the installer and make sure **"Add to PATH"** is checked.

### After Installation

Close and reopen CMD, then verify:

```cmd
node --version
npm --version
```

You should see `v22.x.x` or `v24.x.x` for Node. If `node` is not recognized, see the [Fix Problems](#fix-problems) section.

---

## Step 2 — Install Git (Optional but Recommended)

Git is needed to install OpenClaw from source. For the standard `npm install`, it is not strictly required, but it enables the `git` install method and is useful for troubleshooting.

```cmd
winget install Git.Git
```

After installation, close and reopen CMD, then verify:

```cmd
git --version
```

---

## Step 3 — Install OpenClaw

### Option A: One-Liner Installer _(CMD)_

```cmd
curl -fsSL https://openclaw.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **⚠️ IMPORTANT:** The Windows installer script may hit issues with `winget` or PATH detection. If it fails, use Option B instead.

### Option B: Manual npm Global Install _(more reliable)_

```cmd
npm install -g openclaw@latest
```

If you get `EACCES` or permission errors, open CMD as Administrator and retry.

### Option C: Using pnpm

```cmd
npm install -g pnpm
pnpm add -g openclaw@latest
```

### Verify the Install

```cmd
openclaw --version
```

If `openclaw` is not recognized, you need to fix your PATH:

```cmd
npm config get prefix
```

Take that path and add it to your system PATH. See [Fix Problems](#fix-problems) for details.

---

## Step 4 — Get Your Anthropic API Key

1. Go to [https://console.anthropic.com](https://console.anthropic.com) and log in (or create an account).
2. Navigate to **Settings > API Keys**: [https://console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)
3. Click **"Create Key"**.
4. Give it a descriptive name, e.g., `openclaw-personal`.
5. **Copy the key immediately** — you will NOT be able to see it again.

The key looks like: `sk-ant-api03-xxxxxxxxxxxxxxxxxxxxxxxxxxxx`

6. Go to **Settings > Billing** and set a monthly spending limit. This is critical — OpenClaw is an agent and can consume tokens quickly.

> **💰 COST NOTE:** OpenClaw uses significantly more tokens than a regular chat session. Each agent task may trigger 5–10 API calls, and each call re-sends the full conversation context. Budget accordingly and start with a conservative spending cap (e.g., **$10–20/month** while learning).

---

## Step 5 — Set the API Key (Show & Hide for Security)

Methods are ranked from **most secure** to **least secure**.

---

### Method 1: Session-Only Environment Variable _(most secure)_

Sets the key ONLY for the current CMD session. When you close the terminal, the key disappears from memory.

```cmd
set ANTHROPIC_API_KEY=sk-ant-api03-YOUR_KEY_HERE
```

**Verify:**
```cmd
echo %ANTHROPIC_API_KEY%
```

**Clear from current session:**
```cmd
set ANTHROPIC_API_KEY=
```

| | |
|---|---|
| ✅ PROS | Key is NOT written to disk. Gone when you close CMD. |
| ❌ CONS | You must set it each time you open a new CMD window. |

---

### Method 2: Persistent User Environment Variable

Stores the key so it persists across CMD sessions and reboots.

**Set (and use immediately):**
```cmd
setx ANTHROPIC_API_KEY "sk-ant-api03-YOUR_KEY_HERE"
set ANTHROPIC_API_KEY=sk-ant-api03-YOUR_KEY_HERE
```

> **⚠️ Note:** `setx` does NOT affect the current CMD session. Close and reopen CMD for it to take effect.

**Verify (in a new CMD window):**
```cmd
echo %ANTHROPIC_API_KEY%
```

**Remove:**
```cmd
setx ANTHROPIC_API_KEY ""
```

Or remove via: **System Properties > Environment Variables > User variables**.

**Check for leaks:**
```cmd
set | findstr ANTHROPIC
```

| | |
|---|---|
| ✅ PROS | Persists across sessions. No key in config files. |
| ❌ CONS | Visible to any process running under your user account. |

---

### Method 3: Paste During Onboarding

Run `openclaw onboard`, select **"Anthropic API key"**, and paste when prompted. The key is stored in `~/.openclaw/openclaw.json`.

| | |
|---|---|
| ✅ PROS | Easiest for beginners. |
| ❌ CONS | Key is stored in a **plaintext config file** on disk. |

---

### Method 4: Non-Interactive Onboarding

```cmd
openclaw onboard --anthropic-api-key "%ANTHROPIC_API_KEY%"
```

Useful for scripting and automation.

---

### 🔒 Security Practices

1. **DO NOT** commit your API key to Git or any version control.
2. **DO NOT** share your key in screenshots, logs, or chat messages.
3. Prefer environment variables (Methods 1 or 2) over config file storage.
4. Set a monthly spending limit in the Anthropic Console.
5. Rotate your key periodically at [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys).
6. If you suspect a leak, **regenerate the key immediately**.

---

## Step 6 — Run Onboarding

```cmd
openclaw onboard
```

The onboarding wizard will walk you through:

1. **Security Prompt** — Select "Yes" to continue.
2. **Gateway Binding** — Select **"Loopback"** for security (binds to `127.0.0.1`).
3. **Model Provider** — Select **"Anthropic"**.
4. **Authentication** — Select "Anthropic API key". If `ANTHROPIC_API_KEY` is already set, it may be detected automatically.
5. **Default Model** — Choose your default model (see [Step 7](#step-7--configure-the-default-model) for guidance).

After onboarding completes, select **"Yes"** when asked to restart the service.

**Non-interactive onboarding (for automation):**
```cmd
openclaw onboard --anthropic-api-key "%ANTHROPIC_API_KEY%"
```

---

## Step 7 — Configure the Default Model

Open the OpenClaw config file:

```cmd
notepad %USERPROFILE%\.openclaw\openclaw.json
```

Set your default model in the `agents` section:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-6"
      }
    }
  }
}
```

### Recommended Models

| Model | Description |
|---|---|
| `anthropic/claude-sonnet-4-6` | **Best balance of cost and capability.** Recommended starting point. |
| `anthropic/claude-opus-4-6` | Most capable. ~1.7× more expensive. Use for complex reasoning tasks. |

After editing, save the file and restart the gateway:

```cmd
openclaw daemon restart
```

---

## Step 8 — Security Hardening

### A) Bind Gateway to Loopback

Ensure your config has:

```json
{
  "gateway": {
    "bind": "loopback",
    "port": 18789
  }
}
```

### B) Enable Consent Mode

Requires your approval before OpenClaw executes write or exec commands:

```json
{
  "exec": {
    "ask": "on"
  }
}
```

### C) Set a Spending Limit

Go to [https://console.anthropic.com](https://console.anthropic.com) > **Settings > Billing > Set spend limit**. Start low ($10–20/month) and increase as needed.

### D) Do Not Expose Port 18789 to the Internet

The OpenClaw web UI grants full agent control. **Keep it on localhost only.**

---

## Step 9 — Verify the Installation

Run these diagnostic commands in CMD:

```cmd
openclaw --version
openclaw doctor
openclaw gateway status
openclaw models list
openclaw models status
```

### Expected Results

| Command | Expected Output |
|---|---|
| `openclaw --version` | Prints the installed version |
| `openclaw doctor` | Reports no critical issues |
| `openclaw gateway status` | Shows the gateway is running |
| `openclaw models list` | Shows `anthropic/claude-sonnet-4-6` (or your model) |
| `openclaw models status` | Shows active authentication for Anthropic |

---

## Step 10 — Launch and Use OpenClaw

### A) Terminal Chat (TUI)

```cmd
openclaw
```

Opens an interactive terminal interface for direct chat.

### B) Web UI

```cmd
openclaw dashboard
```

Prints a tokenized URL like:
```
http://127.0.0.1:18789?token=xxxxx
```

Open that URL in your browser. Copy and paste the token if prompted.

### C) Test It

Send a test message like: `"What can you do?"` or `"Howdy, welcome!"`

If you get a response from Claude — it's working! 🎉

---

## Managing Your API Key (Show / Hide / Rotate)

**Check if the key is currently set:**
```cmd
echo %ANTHROPIC_API_KEY%
```

> If it prints the key, it is exposed in the current session. If it prints `%ANTHROPIC_API_KEY%` literally, it is not set.

**Hide the key from the current session:**
```cmd
set ANTHROPIC_API_KEY=
```

**Remove the key from persistent storage:**
```cmd
setx ANTHROPIC_API_KEY ""
```

Then close and reopen CMD.

**Rotate the key:**
1. Go to [https://console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)
2. Delete the old key.
3. Create a new key and copy it.
4. Update your environment:
   ```cmd
   setx ANTHROPIC_API_KEY "sk-ant-api03-NEW_KEY_HERE"
   set ANTHROPIC_API_KEY=sk-ant-api03-NEW_KEY_HERE
   ```
5. Restart the OpenClaw gateway:
   ```cmd
   openclaw daemon restart
   ```
6. Verify:
   ```cmd
   openclaw models status
   ```

**Check for key leaks in config files:**
```cmd
findstr /s /i "sk-ant" %USERPROFILE%\.openclaw\*
```

If this returns results, your key is stored in a config file. Consider switching to environment variables and removing the key from the file.

---

## Useful Commands Reference

| Command | Description |
|---|---|
| `openclaw --version` | Show installed version |
| `openclaw doctor` | Run diagnostic health check |
| `openclaw doctor --fix` | Auto-fix common config issues |
| `openclaw gateway status` | Check if gateway is running |
| `openclaw daemon start` | Start the background daemon |
| `openclaw daemon stop` | Stop the background daemon |
| `openclaw daemon restart` | Restart the daemon |
| `openclaw models list` | List available models |
| `openclaw models status` | Check authentication status |
| `openclaw onboard` | Re-run the setup wizard |
| `openclaw dashboard` | Get the web UI URL with token |
| `openclaw logs --follow` | Stream real-time logs |
| `openclaw status --all` | Full diagnostic report |
| `openclaw config edit` | Open config in your editor |
| `/model MODEL_NAME` | Switch models in chat (e.g., `/model anthropic/claude-opus-4-6`) |
| `/think:high` | Override thinking level per message |

---

## Fix Problems

### `openclaw` is not recognized as a command

**Cause:** npm's global bin directory is not on your PATH.

```cmd
npm config get prefix
```

Add the result to your PATH. For example, if it returns `C:\Users\YourName\AppData\Roaming\npm`:

```cmd
setx PATH "%PATH%;C:\Users\YourName\AppData\Roaming\npm"
```

Close and reopen CMD, then verify: `openclaw --version`

---

### `node` is not recognized as a command

**Cause:** Node.js is not installed or not on PATH.

```cmd
where node
```

If not found, reinstall Node.js from [https://nodejs.org/](https://nodejs.org/) and make sure **"Add to PATH"** is checked during installation.

---

### Node.js version too old (requires v22+)

```cmd
node --version
```

If below `v22`, uninstall the old version and install Node 22 or 24:

```cmd
winget install OpenJS.NodeJS.LTS
```

---

### npm `EACCES` / permission denied during install

Right-click Command Prompt and select **"Run as Administrator"**, then retry:

```cmd
npm install -g openclaw@latest
```

**Alternative:** Change npm's global directory to avoid needing admin:

```cmd
mkdir %USERPROFILE%\.npm-global
npm config set prefix "%USERPROFILE%\.npm-global"
setx PATH "%PATH%;%USERPROFILE%\.npm-global"
```

Close and reopen CMD, then retry the install.

---

### npm `ENOENT` error during installer script

**Cause:** Known issue with the Windows one-liner installer.

**Fix:** Skip the one-liner and install manually:
1. Install Node.js separately (see [Step 1](#step-1--install-nodejs)).
2. Close and reopen CMD.
3. Install OpenClaw via npm: `npm install -g openclaw@latest`

---

### "No API key found for provider 'anthropic'"

```cmd
echo %ANTHROPIC_API_KEY%
```

If empty, set it:
```cmd
set ANTHROPIC_API_KEY=sk-ant-api03-YOUR_KEY_HERE
```

Or re-run onboarding: `openclaw onboard`

---

### `authentication_error: Invalid bearer token`

**Cause:** The API key is malformed, expired, or was revoked.

Check for leading/trailing spaces:
```cmd
echo [%ANTHROPIC_API_KEY%]
```

If you see spaces inside the brackets, re-set the key without them. Verify the key starts with `sk-ant-api03-` and confirm it's active at [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys).

---

### "all in cooldown" — provider temporarily blocked

**Cause:** Repeated authentication failures triggered a cooldown.

1. Wait a few minutes, OR restart the gateway: `openclaw daemon restart`
2. If the issue persists: `openclaw doctor --fix`

---

### `Rate limit exceeded` / HTTP 429 errors

1. Check your tier at [console.anthropic.com](https://console.anthropic.com).
2. Reduce concurrent agents or requests.
3. Start new sessions regularly to avoid large context accumulation.
4. Consider using `claude-sonnet-4-6` instead of `opus` for lower cost.

---

### "Context length exceeded"

Start a new session to reset the conversation context. You can also set compaction mode in config:

```json
{
  "agents": {
    "defaults": {
      "compaction": {
        "mode": "safeguard"
      }
    }
  }
}
```

---

### Slow responses / high latency

1. Switch to `claude-sonnet-4-6` for faster responses.
2. Start new sessions regularly to keep context small.
3. Check your network connection.

---

### `winget` errors during the one-liner installer

```cmd
winget source update
```

If that fails:
```cmd
winget source reset --force
```

Retry the installation, or install Node.js manually instead.

---

### Sharp/libvips build errors during install

Set the environment variable to skip it:

```cmd
set SHARP_IGNORE_GLOBAL_LIBVIPS=1
npm install -g openclaw@latest
```

---

### OpenClaw uses too many tokens / unexpected high costs

1. Set a spending limit in the Anthropic Console immediately.
2. Start new sessions frequently (long sessions = large context = more cost).
3. Use `claude-sonnet-4-6` instead of `opus-4-6` for routine tasks.
4. Monitor usage at [console.anthropic.com/settings/billing](https://console.anthropic.com/settings/billing).

---

## Appendix — WSL2 Alternative

If native Windows CMD gives you persistent trouble, WSL2 is the officially recommended path for running OpenClaw on Windows.

**1. Install WSL2 (open PowerShell as Administrator):**
```powershell
wsl --install
```

**2.** Restart your computer when prompted.

**3.** Open WSL (Ubuntu) from the Start menu.

**4. Inside WSL, install OpenClaw:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**5. Set your API key:**
```bash
export ANTHROPIC_API_KEY="sk-ant-api03-YOUR_KEY_HERE"
```

**6. Persist it across sessions:**
```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-api03-YOUR_KEY_HERE"' >> ~/.bashrc
source ~/.bashrc
```

**7. Run onboarding:**
```bash
openclaw onboard
```

WSL2 provides better stability, file system performance, and compatibility with the full OpenClaw feature set.

---

## Resources

| Resource | Link |
|---|---|
| Official Docs | [https://docs.openclaw.ai](https://docs.openclaw.ai) |
| Anthropic Provider | [https://docs.openclaw.ai/providers/anthropic](https://docs.openclaw.ai/providers/anthropic) |
| Anthropic Console | [https://console.anthropic.com](https://console.anthropic.com) |
| OpenClaw GitHub | [https://github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) |
