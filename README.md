<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://www.autoreg.sh/logo-dark.png">
  <img src="https://www.autoreg.sh/logo.png" alt="AutoReg" height="72">
</picture>

[**Download free**](https://www.autoreg.sh/download) · [Docs](https://docs.autoreg.sh/) · [Pricing](https://www.autoreg.sh/pricing) · [Changelog](CHANGELOG.md)

<a href="https://www.youtube.com/watch?v=HIU2Lds-HeU">
  <img src="https://i.ytimg.com/vi/HIU2Lds-HeU/maxresdefault.jpg" alt="Watch the AutoReg demo on YouTube" width="640">
</a>

</div>

# AutoReg

AutoReg is a test automation desktop app that reads a plain-language spec of your application, generates a complete end-to-end test suite for it, and keeps that suite passing by automatically diagnosing and fixing tests when they break.

## What AutoReg does

| Step | What happens |
|------|-------------|
| **1. Get a spec** | Generate `autoreg.md` for your app using the AutoReg skill — installs in seconds into any repo, application, or project. No spec yet? [Quick Start](#quick-start-no-spec-needed) needs only a URL or Swagger link |
| **2. Generate** | AutoReg opens your app, inspects it live, and generates a full set of test scenarios |
| **3. Plan** | Scenarios are grouped into a logical test plan |
| **4. Run** | Execute individual tests or the whole suite with one click |
| **5. Autoheal** | Failing tests are analyzed, root-caused, and regenerated automatically |

## Prerequisites

- **Operating system:** Windows 10 or later, or macOS 12 or later on Apple Silicon (M1 or later)
- **Your application under test:** a running instance (local or deployed) with a reachable URL
- **Test credentials and sample data** for the app you want to test — usernames/passwords for each role you want covered, and realistic sample values for forms

To generate an `autoreg.md` spec (not needed for [Quick Start](#quick-start-no-spec-needed)), you also need:

- **An editor with an AI coding agent** — VS Code (or a VS Code-compatible editor) running an AI coding agent such as Claude Code, Cursor, GitHub Copilot, Windsurf, or Cline. This is where you install the AutoReg skill and generate `autoreg.md`

## Downloading and installing

1. Go to **[autoreg.sh/download](https://autoreg.sh/download)** and download the installer for your OS.

   | OS | Installer |
   |----|-----------|
   | macOS, Apple Silicon (M1 or later) | `AutoReg-arm64.dmg` — open it and drag AutoReg to Applications |
   | Windows 10+ | `AutoReg Setup.exe` — run it and follow the prompts |

2. Launch AutoReg and sign in with Google, GitHub, or an email and password.

Accounts are free and start with 400 credits, which pay for AI work such as generating and fixing tests. Running a test with the ▶ button uses no credits.

## Quick Start (no spec needed)

1. Click **New Workflow** and enter your app's URL or a Swagger link.
2. Leave the `autoreg.md` box empty and click **Quick start with Reggie**, AutoReg's AI agent.
3. Tell Reggie what you want to test, and it builds your first scenario with you.

You can upgrade to an `autoreg.md` later without losing your scenarios. See the [full Quick Start guide](https://docs.autoreg.sh/guide/start-without-spec).

## Getting started with a spec

1. **Generate your spec.** Install the **AutoReg: Skill Installer** extension in your editor and run it against your app — it produces `autoreg.md`, the spec that describes your app to AutoReg. See [Generating your spec](#generating-your-spec) below.
2. **Create a new workflow** in AutoReg (`Ctrl+N`) — enter a name and your app URL, then select `.autoreg/ui/autoreg.md` or `.autoreg/api/autoreg.md`. AutoReg reuses that folder and saves the `.ar` manifest there under the workflow name.
3. **Watch tests generate** — AutoReg opens your app, works through your spec, and writes out a set of test scenarios and a test plan in real time.
4. **Run your tests** — click the run icon next to any test, or run the whole plan at once.
5. **Autoheal failures** — if a test fails, ask AutoReg to fix it and it will diagnose the failure and regenerate the broken scenario.

## Generating your spec

`autoreg.md` gives AutoReg a full picture of your application — what it does, its URL, test credentials, the features to cover, and the edge cases that matter. AutoReg uses it to generate a complete test suite. It isn't something you write by hand: it's produced by the AutoReg skill, which reads your application and writes the spec for you.

**Installing the skill:**

1. Install the **AutoReg: Skill Installer** extension in your editor.
2. Open it and point it at your project — it detects the AI coding agent already in your workspace (Claude Code, Cursor, GitHub Copilot, Windsurf, Cline, and others) and adds the AutoReg skill to it.
3. Run the skill from your coding agent. It reads through your application and writes a complete `autoreg.md` for you.

**Using the skill:**

- **Agent detected** — type the slash command in your coding agent's chat:
  ```
  /generate-autoreg
  ```
- **No agent detected** — a `generate-autoreg/` folder is created in your workspace with the skill inside it. Reference it directly in your agent's chat:
  ```
  @generate-autoreg/generate-autoreg.md
  ```

The skill installs into any repository, application, or project in a couple of clicks — no configuration required. It also asks you up front for anything it can't figure out on its own, like test credentials and sample form data.

Once generated, select `autoreg.md` in **New Workflow** to start generating tests. The `.ar` manifest, plans, tests, runs, and defect files are stored under your app source's `.autoreg/` folder. Re-run the skill when your app changes rather than editing the spec by hand.

## Talking to AutoReg

Most day-to-day work happens by typing requests into AutoReg's chat panel. Examples:

**Generating tests**
```
"Generate tests for my workflow at /path/to/workflow"
"Regenerate all tests"
"Add a test for the export CSV button"
```

**Running tests**
```
"Run all tests"
"Run scenario-003"
"Stop tests"
```

**Fixing failures**
```
"Fix the failing tests"
"Why is scenario-004 failing?"
"Heal all failing tests"
```

**Editing**
```
"Add a test scenario for password reset"
"Update scenario-002 to use the new modal selector"
"Delete scenario-011"
"Organize the plan into sections"
```

**Inspecting your app**
```
"Take a snapshot of https://myapp.example.com/dashboard"
"Show me the plan"
```

## Reviewing and editing tests manually

Every generated test is a plain JSON file that you can open and edit directly from the sidebar. Each test is a sequence of steps such as navigating, clicking, filling in fields, and asserting on page content — so you can tweak a selector, add a wait, or adjust an expected value without regenerating the whole test.

Every run produces a log, screenshots, and (if enabled) a video recording, so you can see exactly what happened at each step of a test.

## Keyboard shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+N` | New Workflow |

## Choosing an AI model

AutoReg works out of the box with its default model. You can switch models at any time from the chat composer without restarting the app.

## Logs

If you need to report an issue, AutoReg keeps a rotating log of app activity:

| OS | Path |
|----|------|
| Windows | `%APPDATA%\AutoReg\logs\autoregDDMMYYYY.log` |
| Mac | `~/Library/Logs/AutoReg/autoregDDMMYYYY.log` |

## Learn more

The [full documentation](https://docs.autoreg.sh/) covers each of these topics in depth, including the complete guide to generating `autoreg.md`, the test step reference, and troubleshooting tips.
