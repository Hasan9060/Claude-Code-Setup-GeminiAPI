# 🚀 Claude Code CLI + Google Gemini (Setup Guide)

A clean and simple guide to set up **Claude Code** using **Google Gemini models** through `claude-code` and `claude-code-router`.
This setup works completely free using the Google AI Studio API key.

---

## ⭐ Features

* Free Gemini API integration
* Works on Windows
* Simple router setup
* Claude-style coding experience
* No paid keys required

---

## 📌 Prerequisites

### ✔ Check Node.js

Open PowerShell:

```bash
node --version
```

If it's **18.x or higher**, you're good to go.

If not, download the latest LTS version:
[https://nodejs.org](https://nodejs.org)

---

## 🔑 Step 1: Get Your Google API Key

1. Visit: [https://aistudio.google.com](https://aistudio.google.com)
2. Click **Get API Key**
3. Select **Create API Key**
4. Copy your key (`AIzaSy..............`)

Keep it safe.

---

## 🛠 Step 2: Install the Required CLI Tools

Run PowerShell **as Administrator**:

```bash
npm install -g @anthropic-ai/claude-code @musistudio/claude-code-router
```

This installs both tools globally.

---

## 📁 Step 3: Create Configuration Folders

Run in normal PowerShell:

```bash
mkdir $HOME/.claude-code-router
mkdir $HOME/.claude
```

---

## ⚙️ Step 4: Create the Router Configuration

Windows doesn't support `EOF` blocks, so use Notepad:

```bash
notepad $HOME/.claude-code-router/config.json
```

Paste this:

```json
{
  "LOG": true,
  "LOG_LEVEL": "info",
  "HOST": "127.0.0.1",
  "PORT": 3456,
  "API_TIMEOUT_MS": 600000,
  "Providers": [
    {
      "name": "gemini",
      "api_base_url": "https://generativelanguage.googleapis.com/v1beta/models/",
      "api_key": "$GOOGLE_API_KEY",
      "models": [
        "gemini-2.5-flash",
        "gemini-2.0-flash"
      ],
      "transformer": {
        "use": ["gemini"]
      }
    }
  ],
  "Router": {
    "default": "gemini,gemini-2.5-flash",
    "background": "gemini,gemini-2.5-flash",
    "think": "gemini,gemini-2.5-flash",
    "longContext": "gemini,gemini-2.5-flash",
    "longContextThreshold": 60000
  }
}
```

Save and close.

---

## 🔧 Step 5: Add Your API Key to Environment Variables

Open PowerShell as **Administrator**:

```powershell
[System.Environment]::SetEnvironmentVariable('GOOGLE_API_KEY', 'YOUR_API_KEY_HERE', 'User')
```

Restart PowerShell and verify:

```bash
echo $env:GOOGLE_API_KEY
```

---

## 🧪 Step 6: Verify Installation

Run:

```bash
claude --version
ccr version
echo $env:GOOGLE_API_KEY
```

If all commands return output without errors, everything is installed correctly.

---

## ▶️ Step 7: Start Using Claude Code

### Terminal 1: Start the Router

```bash
ccr start
```

You should see:

```
✔ Service started successfully
```

### Terminal 2: Open Claude Code in Your Project

```bash
cd your-project-folder
ccr code
```

---

## 💬 Step 8: Test the Setup

Inside Claude Code, type:

```
hi
```

If you get a response, your **Claude Code + Gemini** setup is complete.

