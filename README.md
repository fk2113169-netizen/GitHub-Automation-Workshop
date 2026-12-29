# How to automate GitHub with Antigravity CLI

[![Number of forks](https://img.shields.io/github/forks/fk2113169-netizen/GitHub-Automation-Workshop?style=for-the-badge&label=forks&color=1f5eff)](https://github.com/fk2113169-netizen/GitHub-Automation-Workshop/forks) [![Number of stars](https://img.shields.io/github/stars/fk2113169-netizen/GitHub-Automation-Workshop?style=for-the-badge&label=stars&color=0f9d58)](https://github.com/fk2113169-netizen/GitHub-Automation-Workshop)

**Slides: [fk2113169-netizen.github.io/GitHub-Automation-Workshop](https://fk2113169-netizen.github.io/GitHub-Automation-Workshop/)**

Open them beside this page. Every command there has a Copy button.

Antigravity CLI is a helper that lives in your terminal. You write what you want in plain English, and it writes the files, runs the Git commands and talks to GitHub for you. This page takes you from an empty computer to a project that checks itself, updates itself and puts itself online.

1. [Install the three programs](#step-1-install-the-three-programs)
2. [Sign in to both](#step-2-sign-in-to-both)
3. [Start Antigravity in a folder](#step-3-start-antigravity-in-a-folder)
4. [Ask it to create your repo](#step-4-ask-it-to-create-your-repo)
5. [Ask it to automate the repo](#step-5-ask-it-to-automate-the-repo)
6. [See the automation run](#step-6-see-the-automation-run)
7. [Give it a job, and approve the result](#step-7-give-it-a-job-and-approve-the-result)

More: [workshop task](#workshop-task-add-yourself), [what the automations look like inside](#what-the-automations-look-like-inside), [stay safe](#stay-safe), [something broke?](#something-broke)

You need a [GitHub account](https://github.com/signup) and a [Google account](https://accounts.google.com/signup). Antigravity signs in with Google.

## Step 1: Install the three programs

Git saves your work, GitHub CLI connects to your GitHub, and Antigravity CLI does the thinking. Open your terminal and run the lines for your computer.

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

Close the terminal and open a new one, then check all three. Each should answer with a number.

```
git --version
gh --version
agy --version
```

## Step 2: Sign in to both

```
gh auth login --web --git-protocol https --scopes workflow
agy login
```

For GitHub, copy the short code it shows, press Enter, and paste the code in your browser. The word `workflow` in that line matters: without it, GitHub refuses automation files. For Antigravity, choose your Google account.

Check that it worked:

```
gh auth status
agy -p "Say hello"
```

## Step 3: Start Antigravity in a folder

| Computer | Command |
|---|---|
| CMD | `mkdir my-first-automation && cd my-first-automation && agy` |
| PowerShell | `mkdir my-first-automation; cd my-first-automation; agy` |
| Mac | `mkdir my-first-automation && cd my-first-automation && agy` |

If it asks, choose **Yes, I trust this folder**. From here you paste requests in plain English. Antigravity shows each command before it runs. Read it, then allow it. Type `/quit` to leave.

## Step 4: Ask it to create your repo

```
Make a one-page website about me in index.html, and a README.md that says what this project is. Ask me what you need to know first. Then create a new public GitHub repo called my-first-automation from this folder, commit everything and push it. If Git has no name or email set, set them for this repo only, using my GitHub username and my GitHub noreply email. Give me the link.
```

## Step 5: Ask it to automate the repo

Paste these one at a time. Each one is a separate automation.

**Check every change.** GitHub tests your project each time something is pushed.

```
Add a GitHub Actions workflow in .github/workflows/check.yml. On every push and pull request it should check that README.md is not empty and that index.html exists and has a title. Explain each line to me before you save it. Then commit it and push it.
```

**Do something every week.** GitHub works on a schedule, even while your computer is off.

```
Add a GitHub Actions workflow in .github/workflows/weekly.yml. Every Monday at 04:00 UTC it should add one line to LOG.md with the date and the number of files in the project, then commit and push it. Also let me start it by hand. Then commit the workflow and push it.
```

**Go online after every push.** Your page gets a public address and updates by itself.

```
Turn on GitHub Pages for this repo, using the main branch and the root folder. Use the gh command. Then give me the address of my page.
```

**In one line, without opening Antigravity.** This writes the file, and you send it yourself:

```
agy --mode accept-edits -p "Write .github/workflows/check.yml. On every push and pull request, use actions/checkout@v6 and fail if index.html is missing or has no title tag. Only write the file, do not run commands."
git add .
git commit -m "Check every change"
git push
```

## Step 6: See the automation run

```
gh run list
```

A green tick means it passed. To read what went wrong after a red cross, or to start the weekly one now:

```
gh run view --log-failed
gh workflow run weekly.yml
```

You can see the same on GitHub, in the **Actions** tab of your repo. If something failed, paste this into Antigravity:

```
The last GitHub Actions run failed. Read its log with the gh command, tell me in plain words what went wrong, then fix it and push again.
```

## Step 7: Give it a job, and approve the result

This is how teams work. Antigravity makes the change on a copy, called a branch, and you decide whether it goes in.

```
Make a branch called dark-mode. Add a dark mode button to index.html. Commit it, push it, and open a pull request with the gh command.
```

Look at it first. Merge it only if you like it:

```
gh pr view dark-mode --web
gh pr merge dark-mode --squash --delete-branch
```

Your check from step 5 runs on the pull request by itself, and your page updates after you merge.

## Workshop task: add yourself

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

## What the automations look like inside

You don't have to write these yourself, but it helps to know what Antigravity is making for you. GitHub's own robot is called **GitHub Actions**. A small file in the folder `.github/workflows/` tells it when to start and what to do.

Every automation has the same three parts:

| Part | Question it answers | Example |
|---|---|---|
| `on` | When? | On every push, or every Monday |
| `runs-on` | On which computer? | One that GitHub lends you |
| `steps` | What should it do? | Get the files, then run a command |

In a fork, open the **Actions** tab first and turn workflows on.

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
