# GitHub Automation Workshop

[![Number of forks](https://img.shields.io/github/forks/fk2113169-netizen/GitHub-Automation-Workshop?style=for-the-badge&label=forks&color=1f5eff)](https://github.com/fk2113169-netizen/GitHub-Automation-Workshop/forks) [![Number of stars](https://img.shields.io/github/stars/fk2113169-netizen/GitHub-Automation-Workshop?style=for-the-badge&label=stars&color=0f9d58)](https://github.com/fk2113169-netizen/GitHub-Automation-Workshop/stargazers)

Learn to make GitHub do the work for you, using Antigravity CLI.

**[Open the slides](https://fk2113169-netizen.github.io/GitHub-Automation-Workshop/)** to follow along. Every command has a Copy button.

In this workshop you will **fork this repo, add your own README, and send it back**, and you will do it by asking in plain English. After that, there are three automations you can copy into any project.

- [What you need](#what-you-need)
- [Your task: add yourself](#your-task-add-yourself)
- [Doing it by hand](#doing-it-by-hand)
- [How to automate GitHub](#how-to-automate-github)
- [Stay safe](#stay-safe)
- [Something broke?](#something-broke)

## What you need

1. A GitHub account: [github.com/signup](https://github.com/signup)
2. A Google account, to sign in to Antigravity: [accounts.google.com/signup](https://accounts.google.com/signup)
3. Three programs. Open your terminal and run the lines for your computer.

**Windows, CMD**

```bat
winget install --id Git.Git -e --source winget
winget install --id GitHub.cli --source winget
curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd && del install.cmd
```

**Windows, PowerShell**

```powershell
winget install --id Git.Git -e --source winget
winget install --id GitHub.cli --source winget
irm https://antigravity.google/cli/install.ps1 | iex
```

**Mac** (the second line needs [Homebrew](https://brew.sh); without it, use the installer from [cli.github.com](https://cli.github.com))

```bash
xcode-select --install
brew install gh
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Close the terminal, open a new one, and sign in to both:

```
gh auth login --web --git-protocol https --scopes workflow
agy login
```

## Your task: add yourself

Make a folder and start Antigravity in it.

| Computer | Command |
|---|---|
| CMD | `mkdir workshop && cd workshop && agy` |
| PowerShell | `mkdir workshop; cd workshop; agy` |
| Mac | `mkdir workshop && cd workshop && agy` |

Then paste these requests, one at a time. Antigravity asks before it runs a command. Read it, then allow it.

**1. Fork this repo**

```
Use the gh command to fork fk2113169-netizen/GitHub-Automation-Workshop to my GitHub account, and clone my fork into this folder.
```

**2. Add your README**

```
In my fork, make a new branch called add-me. Ask me what I study and what I want to build. Then write a short README about me in students/MY-GITHUB-USERNAME/README.md, using my real GitHub username. Do not change any other file.
```

**3. Send it back**

```
Commit my README, push the branch to my fork, and open a pull request to fk2113169-netizen/GitHub-Automation-Workshop. If Git has no name or email set, set them for this repo only, using my GitHub username and my GitHub noreply email.
```

You get a link to your pull request. GitHub checks it by itself: a green tick means it is ready, a red cross means something other than your own README changed. When it is merged, your page is part of this repo.

**This repo accepts one file from each person:** `students/YOUR-GITHUB-USERNAME/README.md`. Anything else is refused. The [file that does this](.github/workflows/readme-only.yml) is an automation too, so have a look at it.

### Later: two more requests

Wait until your first pull request is merged. Then paste these, one at a time. Each one becomes its own pull request.

**Add one more thing**

```
Update my fork from fk2113169-netizen/GitHub-Automation-Workshop and start a new branch called add-more from main. Ask me for one thing I learned today and add it to the end of my own README in the students folder. Change nothing else. Commit it, push it to my fork, and open a pull request to fk2113169-netizen/GitHub-Automation-Workshop.
```

**Add live counters**

```
Update my fork from fk2113169-netizen/GitHub-Automation-Workshop and start a new branch called add-counters from main. At the very top of my own README in the students folder, add shields.io badges that show the live forks and stars of fk2113169-netizen/GitHub-Automation-Workshop. Change nothing else. Commit it, push it to my fork, and open a pull request to fk2113169-netizen/GitHub-Automation-Workshop.
```

This is how people work on real projects: small changes, sent one at a time.

Your README is public. Leave out your phone number, address and student ID. There is an example in [students/example](students/example/README.md).

## Doing it by hand

This is what Antigravity does for you. Put your own username in place of `USERNAME`.

```
gh repo fork fk2113169-netizen/GitHub-Automation-Workshop --clone
cd GitHub-Automation-Workshop
git switch -c add-me
```

Make the file `students/USERNAME/README.md` and write in it. Then:

```
git add students/USERNAME/README.md
git commit -m "Add USERNAME"
git push -u origin add-me
gh pr create --repo fk2113169-netizen/GitHub-Automation-Workshop --head USERNAME:add-me --title "Add USERNAME" --body "My README from the workshop"
```

## How to automate GitHub

GitHub has a robot built in, called **GitHub Actions**. You put a small file in the folder `.github/workflows/`. The file says **when** something should happen and **what** to do. From then on GitHub does it, even when your computer is off.

Every automation has the same three parts:

| Part | Question it answers | Example |
|---|---|---|
| `on` | When? | On every push, or every Monday |
| `runs-on` | On which computer? | One that GitHub lends you |
| `steps` | What should it do? | Get the files, then run a command |

Try these in a project of your own. In a fork, open the **Actions** tab first and turn workflows on.

### 1. Check every change

Save this as `.github/workflows/check.yml`. Every time somebody pushes, GitHub checks that the project has a README that is not empty. You get a green tick or a red cross.

```yaml
name: Check the README

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: The README must exist and have something in it
        run: |
          if [ ! -s README.md ]; then
            echo "README.md is missing or empty"
            exit 1
          fi
          echo "README.md is fine"
```

### 2. Do something every week

Save this as `.github/workflows/weekly.yml`. Every Monday at 04:00 UTC, GitHub adds the date and the number of files to `LOG.md` and saves it, without you.

```yaml
name: Weekly log

on:
  schedule:
    - cron: "0 4 * * 1"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  log:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Write one line in the log
        run: echo "- $(date -u +%F), $(git ls-files | wc -l) files" >> LOG.md
      - name: Save it
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add LOG.md
          git commit -m "Weekly log"
          git push
```

`workflow_dispatch` adds a **Run workflow** button in the Actions tab, so you can test it without waiting for Monday.

### 3. Put a website online after every push

You need no file for this one, only an `index.html` in your project.

1. On GitHub, open your project and go to **Settings**, then **Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Choose the branch **main** and the folder **/ (root)**, then **Save**.

After a minute or two your site is at `https://USERNAME.github.io/PROJECT-NAME/`. Every push updates it.

### Or just ask

You do not have to write these files yourself. Start `agy` in your project and say what you want:

```
Add a GitHub Actions workflow that checks my README on every push. Explain each line to me before you save it. Then commit it and push it.
```

To see how it went:

```
gh run list
```

## Stay safe

- **Read before you allow.** Antigravity shows each command first. If you do not understand it, ask what it does.
- **Never put a password or key in a project.** If an automation needs one, keep it in **Settings**, then **Secrets and variables**, then **Actions**.
- **Give each automation as little power as it needs.** That is the `permissions` part. Use `contents: read` unless it has to save something.

## Something broke?

| What you see | What to do |
|---|---|
| "not recognized" or "command not found" | Close the terminal and open a new one |
| `irm` is not recognized | You are in CMD, so use the CMD line |
| `&&` gives an error | You are in PowerShell, so use the PowerShell line |
| "Please tell me who you are" | Ask Antigravity: "Set my Git name and email for this repo, using my GitHub username and noreply email" |
| Permission denied when you push | You are pushing to the original. Push to your own fork |
| Red cross on your pull request | Tell Antigravity: "Keep only my own README in this pull request" |
| Pushing a workflow file is refused | Run `gh auth refresh --scopes workflow` and try again |

If this helped you, give the repo a star.
