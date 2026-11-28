# Day 1 — Tools, Linux, Git, and the Agile board

**Goal:** by the end of today your laptop is a working Java dev machine, you're comfortable in a terminal, your repo is cloned locally, and your sprint board exists.
**Time:** about 2–3 hours. **You do every step yourself.** If something errors, paste the exact error to Claude and say what you already tried.

Read Part A first (about 25 minutes). Don't skip it: the "check yourself" questions at the end of each concept are the same ones interviewers ask.

---

## Part A — Concepts (read first)

### 1. The JDK, the JRE, and the JVM
When you write `Hello.java`, the **compiler** (`javac`) doesn't turn it into Windows or Mac machine code. It turns it into **bytecode** (`Hello.class`), a neutral instruction set. The **JVM** (Java Virtual Machine) is a program that reads bytecode and runs it on whatever computer it's installed on.

- **JVM:** runs bytecode.
- **JRE:** the JVM plus Java's standard libraries (`String`, `List`, networking, and so on). Enough to *run* Java.
- **JDK:** the JRE plus the developer tools (`javac`, `jar`, debugger). What you need to *build* Java.

**Why it matters:** "compile once, run anywhere" is why big organizations (including government systems) standardize on Java. The same `.jar` runs on a developer's Mac and a Linux server.

We'll use **JDK 21**, a *long-term support (LTS)* release, meaning it gets security fixes for years. Enterprises pick LTS versions. **Temurin** is a free, widely used build of the JDK.

> **Check yourself:** If you only want to *run* a Java app on a server, do you need the full JDK? What does `javac` produce?

### 2. The terminal and Linux
A **shell** (bash or zsh) is a program that reads commands you type and runs them. Linux servers usually have no desktop at all, so the terminal is how you deploy, read logs, and debug. The SBS posting lists Unix/Linux for exactly this reason.

Key ideas:
- **The filesystem is one tree** starting at `/`. Your home folder is `~`.
- **Your current directory** is where commands run. `pwd` prints it, `cd` changes it.
- **Environment variables** are named settings every program can read, like `PATH` (the folders the shell searches for programs). That's why `java` "just works" after installing: its folder is on your `PATH`.
- **Pipes** (`|`) send one command's output into another: `ls -la | grep java`.

On **Windows**, install **WSL** (Windows Subsystem for Linux) with Ubuntu so you get a real Linux terminal. On **Mac**, the built-in Terminal is Unix already.

> **Check yourself:** What does `PATH` do? What's the difference between `/home/joe/projects` and `projects`?

### 3. Git
Git saves **snapshots** of your project called **commits**. Each commit records what changed, who changed it, and why (the commit message).

- **Repository (repo):** the project plus its full history. Yours lives on GitHub (the *remote*, called `origin`) and soon on your laptop (the *local* copy).
- **Branch:** a separate line of work. `main` is the stable line; you make a new branch for each task so `main` stays working.
- **Pull request (PR):** a request on GitHub to merge your branch into `main`. This is where **code review** happens on real teams.
- The daily loop: `git pull` → `git switch -c my-branch` → edit → `git add` → `git commit -m "..."` → `git push` → open a PR → merge.

> **Check yourself:** Why not commit straight to `main`? What's the difference between `git commit` and `git push`?

### 4. Agile, sprints, and the board
Agile means building in small pieces and adjusting as you learn, instead of planning everything up front.
- **Backlog:** the list of all work, written as **Issues** (one per task).
- **Sprint:** a fixed time box (ours is one week) where you commit to a set of Issues.
- **Standup:** a daily check: what I did yesterday, what I'll do today, what's blocking me.
- **Retro:** at the end of a sprint, what went well, and what to change.

You'll run a solo version on a **GitHub Projects** board. In an interview, "I ran my project in one-week sprints with a backlog and retros" is a concrete Agile answer.

> **Check yourself:** What's the difference between the backlog and a sprint?

---

## Part B — Tasks (you do these)

### Task 1: Install the tools (≈ 45 min)
1. **Windows only:** open PowerShell as Administrator and run `wsl --install`, restart, and finish the Ubuntu setup. Do the rest of today *inside the Ubuntu terminal*.
2. **Install JDK 21 (Temurin):**
   - Ubuntu/WSL: `sudo apt update && sudo apt install -y openjdk-21-jdk` is fine. (Or use SDKMAN: `curl -s "https://get.sdkman.io" | bash`, then `sdk install java 21-tem`.)
   - Mac: `brew install --cask temurin@21` (needs Homebrew), or download from adoptium.net.
3. **Install Git:** Ubuntu `sudo apt install -y git`; Mac `xcode-select --install`.
4. **Install IntelliJ IDEA Community Edition** from jetbrains.com. (On Windows, IntelliJ can open projects inside WSL.)
5. Verify:
   ```bash
   java -version     # should say 21
   javac -version    # should say 21
   git --version
   ```

### Task 2: Terminal practice (≈ 30 min)
Type these yourself (no copy-paste) and say out loud what each one does:
```bash
pwd
ls -la ~
mkdir -p ~/practice/day1 && cd ~/practice/day1
echo "hello linux" > notes.txt
cat notes.txt
echo "second line" >> notes.txt     # what's the difference between > and >> ?
grep second notes.txt
echo $PATH
which java                          # where does the java command live?
curl -s "https://api.open-meteo.com/v1/forecast?latitude=39.29&longitude=-76.61&current=temperature_2m,apparent_temperature"
```
That last line is a sneak peek: it's the real weather API your app will call. Find `apparent_temperature` in the output. That's the "feels like." (Swap in your own city's latitude/longitude.)

**Mini challenge:** write a tiny Java program by hand, no IDE:
```bash
cd ~/practice/day1
```
Create `Hello.java` with a `main` method that prints "Hello, WhatToWear". Then run `javac Hello.java`, then `ls` (what new file appeared?), then `java Hello`. You just did by hand what Maven will automate on Day 2.

### Task 3: Git setup and clone (≈ 20 min)
Your GitHub repo `whattowear` already exists, so you'll clone it rather than create it.
```bash
git config --global user.name "Your Name"
git config --global user.email "the-email-on-your-github-account"
git config --global init.defaultBranch main
```
Set up authentication: either the GitHub CLI (`gh auth login`) or an SSH key (search "GitHub docs: generating a new SSH key"). Then:
```bash
mkdir -p ~/projects && cd ~/projects
git clone <your repo URL from the green "Code" button>
cd whattowear
git log --oneline
```
Add a Java `.gitignore`: on GitHub, use "Add file → Create new file", name it `.gitignore`, and choose the **Java** template (or add `target/`, `*.class`, `.idea/`, `*.iml` yourself). Then `git pull` locally and confirm it arrived.

### Task 4: The Agile board (≈ 30 min)
1. On GitHub, go to your profile → **Projects** → **New project** → **Board**. Name it "WhatToWear". Columns: **Backlog**, **In Progress**, **Done**.
2. In the `whattowear` repo, create **15 Issues**, one per day in `docs/PLAN.md` (for example "Day 2: First Spring Boot app"). Paste each day's checklist into its Issue body.
3. Add all Issues to the board. Create three **milestones**: Sprint 1, Sprint 2, Sprint 3, and assign Days 1–5, 6–12, and 13–15.
4. Move "Day 1" to **In Progress** now, and to **Done** when you finish.

### Task 5: The learning log (≈ 10 min)
Create `docs/learning-log.md` and write your first entry:
```markdown
## Day 1 — <date>
- What I learned:
- What confused me:
- Interview talking point:
```

---

## Done when
- [ ] `java -version` and `javac -version` both show 21
- [ ] You compiled and ran `Hello.java` by hand
- [ ] The repo is cloned locally and has a Java `.gitignore`
- [ ] The board exists with 15 Issues across 3 sprint milestones
- [ ] Your first learning-log entry is written

## Interview questions to practice tonight
From `docs/INTERVIEW_PREP.md`, section 4 → Day 1: JDK vs. JRE vs. JVM, the Git contribution workflow, sprint/standup/retro, and finding which process uses port 8080.

**When you're done,** tell Claude what your `java -version` output says and paste your learning-log entry. Claude will review it and give you the Day 2 lesson.
