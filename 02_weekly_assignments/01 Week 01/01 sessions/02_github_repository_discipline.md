# Session 02 — GitHub Repository Discipline

## 1. Session mission

In this session, the intern learns how to use GitHub as an engineering project record, not as a random upload folder. The goal is not to memorize commands for a quiz. The goal is to understand how technical work becomes reviewable, reproducible, and trustworthy.

By the end of this session, the intern must be able to:

1. Explain the difference between Git and GitHub.
2. Create or connect a repository.
3. Build the Week 01 folder structure.
4. Use Git commands with understanding.
5. Commit meaningful checkpoints.
6. Push work to GitHub.
7. Verify the online repository.
8. Document what every command did.
9. Explain the repository to a mentor or interviewer.

## 2. What this concept means

A GitHub repository is a professional project space. It can contain code, documentation, diagrams, test logs, evidence, decisions, and history.

A professional project space is more than storage. It is a place where technical work is organized so another person can understand the purpose, inspect the files, review the history, reproduce the result, and trust the evidence.

Git is the version control system that records changes over time. GitHub is the online platform that hosts Git repositories and makes them easier to share, review, and collaborate on.

Think of it this way:

```text
Git = the history engine
GitHub = the online review and collaboration space
Repository = the project record
Commit = a saved checkpoint
```

## 3. Why it matters

Without repository discipline, a project becomes a pile of files.

With repository discipline, it becomes a story:

- What was the project?
- What changed?
- Why did it change?
- What evidence exists?
- What still needs work?
- What did the intern learn?

A good repository tells a reviewer that the intern can organize technical work. It also shows that the intern understands that engineering is not only about making something work once. Engineering is about creating work that can be reviewed, trusted, repeated, improved, and explained.

## 4. Professional context

In professional engineering, GitHub or similar systems are used to:

- Track code changes.
- Review contributions.
- Share technical documentation.
- Manage issues and bugs.
- Store project evidence.
- Preserve design decisions.
- Support collaboration.
- Help future team members understand how the system evolved.

A repository is often the first thing a mentor, recruiter, or technical reviewer sees. A messy repository creates doubt. A clean repository creates trust.

In an internship interview, the intern may say, “I built an embedded LED status controller.” That statement becomes stronger if the intern can also show a GitHub repository with code, diagrams, measurements, test logs, troubleshooting evidence, and commit history.

## 5. A common intern misconception

Many beginners think GitHub is only a place to upload final code. That is not the professional mindset.

GitHub is not only the final destination. GitHub is the engineering record of how the work evolved.

A weak workflow looks like this:

```text
Do everything locally → upload final files → write "final" → hope reviewer understands
```

A stronger engineering workflow looks like this:

```text
Create structure → add notes → add code → test → fix → measure → document → commit each meaningful step
```

The second workflow shows growth, reasoning, and evidence.

## 6. Key vocabulary

| Term | Meaning |
|---|---|
| Git | Version control system used to track changes on the intern's computer. |
| GitHub | Online platform for hosting and reviewing Git repositories. |
| Repository | Project space that stores files and history. |
| Working directory | The local folder where files are edited. |
| Stage | Prepare selected files to be included in the next commit. |
| Commit | A saved checkpoint of staged changes. |
| Commit message | A short explanation of what changed. |
| Branch | A line of development inside a repository. |
| Main branch | The primary branch of the project. |
| Remote | The online repository connection, usually on GitHub. |
| Origin | Common nickname for the main remote repository. |
| Push | Upload local commits to GitHub. |
| Pull | Download changes from GitHub to the local computer. |
| Clone | Copy a repository from GitHub to a local computer. |
| README | Main explanation file for a project. |

## 7. The beginner learning paths

The intern may complete this session using one of three paths. The mentor may assign a path based on readiness.

### Path A — GitHub Website Path

Use this path if the intern is completely new to GitHub.

The intern learns:

- How to create a repository.
- How to upload files.
- How to create folders.
- How to edit `README.md` online.
- How to verify that work is visible.

This path is acceptable for Week 01 only if the intern documents what was done and can explain the repository structure.

### Path B — GitHub Desktop Path

Use this path if the intern is comfortable installing software but not comfortable with terminal commands.

The intern learns:

- How to clone a repository.
- How to see changed files.
- How to write commit messages.
- How to push changes.
- How to review history.

### Path C — Command Line Git Path

Use this path if the intern is ready to use Git from the terminal.

The intern learns:

- `git --version`
- `cd`
- `git init`
- `git status`
- `git add`
- `git commit`
- `git branch`
- `git remote`
- `git push`
- `git log`

This session documents the command-line path in detail because every command must be understood, not copied blindly.

## 8. Tool use policy

The intern may use ChatGPT, GitHub Desktop, VS Code, Copilot, tutorials, or official documentation.

However, the intern may not submit work they do not understand.

Every tool-assisted action must be explainable. If ChatGPT helps write a command, the intern must document:

1. What command was used.
2. What the command does.
3. What result was expected.
4. What happened after running it.
5. How the intern verified it.

The ORION rule is simple:

```text
Use tools, but do not outsource your understanding.
```

## 9. Do not skip the learning rule

Blind execution is not acceptable.

Blind execution means:

- Copying commands without knowing what they do.
- Uploading files without understanding the folder structure.
- Asking ChatGPT to generate the entire repository and submitting it without review.
- Using GitHub Desktop without knowing what changed.
- Making commits with messages like `final`, `update`, or `stuff`.

The intern may use tools, but the intern must own the explanation.

## 10. Before running Git commands

Before using Git commands, the intern must have:

1. Git installed.
2. A GitHub account.
3. A local folder created for the project.
4. A GitHub repository created online named `orion-engineering-labs`.
5. The GitHub repository URL copied.

Example local project location:

```text
Documents/
└── orion-engineering-labs/
    └── week_01_electrical_foundations/
```

The terminal must be opened inside the project root folder:

```text
orion-engineering-labs/
```

Not inside `Documents`, not inside `Downloads`, and not inside a random folder.

## 11. Optional Git onboarding support structure

The baseline Week 01 repository structure is defined in the README and assignment.

If Git is new to the intern, the following optional support artifacts can be added to make the repository setup process easier to verify and explain:

```text
orion-engineering-labs/
└── week_01_electrical_foundations/
    ├── README.md
    ├── code/
    │   └── led_status_controller/
    │       └── led_status_controller.ino
    ├── diagrams/
    │   └── circuit_diagram.png
    ├── docs/
    │   ├── concept_notes.md
    │   ├── git_command_log.md
    │   ├── git_commit_history.md
    │   ├── engineering_mindset_notes.md
    │   ├── ohms_law_resistor_calculation.md
    │   ├── component_notes.md
    │   └── troubleshooting_notes.md
    ├── evidence/
    │   ├── evidence_index.md
    │   ├── git_version_check.png
    │   ├── git_status_after_init.png
    │   ├── git_status_after_add.png
    │   ├── git_log_after_first_commit.png
    │   ├── github_repository_online.png
    │   ├── breadboard_photo.jpg
    │   └── multimeter_measurement_photo.jpg
    ├── test_logs/
    │   ├── test_log.md
    │   ├── measurement_table.md
    │   └── timing_observations.md
    └── weekly_report.md
```

## 12. Folder purpose

| Folder/File | Purpose |
|---|---|
| `README.md` | Main explanation of the Week 01 project. |
| `code/` | Arduino or PlatformIO source code. |
| `diagrams/` | Circuit diagrams and wiring drawings. |
| `docs/` | Concept notes, calculations, commit history, troubleshooting records, and optional Git learning logs. |
| `evidence/` | Photos, screenshots, and measurement evidence, plus optional Git onboarding screenshots. |
| `test_logs/` | Test cases, actual results, and pass/fail notes. |
| `weekly_report.md` | Final reflection and engineering summary. |

## 13. File naming discipline

Use names that explain the content.

Weak file names:

```text
final.png
thing.jpg
newcode.ino
report-final-final.md
teststuff.md
```

Strong file names:

```text
breadboard_led_status_controller.jpg
multimeter_pin8_high_measurement.jpg
led_status_controller.ino
week_01_test_log.md
week_01_troubleshooting_notes.md
```

Good file names reduce confusion. They help the mentor review the work faster and help the intern understand the project later.

## 14. Git command learning block — first repository setup

This section documents the minimum Git command workflow required to create a local repository, save the Week 01 project structure, connect the local repository to GitHub, and upload the work.

Do not copy and run commands blindly. For every command, the intern must understand:

1. What the command does.
2. Where the command must be executed.
3. What should happen after running it.
4. How to verify that it worked.
5. What mistake could happen.

## 15. Command 0 — Check Git is installed

```bash
git --version
```

### What it means

This command checks whether Git is installed on the computer.

### Explanation by part

| Part | Meaning |
|---|---|
| `git` | Calls the Git program. |
| `--version` | Asks Git to display the installed version. |

### Expected result

The terminal should show something similar to:

```text
git version 2.45.0
```

The exact number may be different.

### If it fails

If the terminal says Git is not recognized, Git is not installed or not available in the system path.

### How to validate

The intern should save a screenshot showing the Git version result.

### Recommended evidence if Git is new

```text
evidence/git_version_check.png
```

### Intern explanation

```text
I used git --version to confirm Git was installed before trying to create or manage a repository.
```

## 16. Command 1 — Navigate to the project folder

Example on Windows PowerShell or Git Bash:

```bash
cd Documents/orion-engineering-labs
```

If the path has spaces:

```bash
cd "Documents/orion-engineering-labs"
```

### What it means

`cd` means change directory. It moves the terminal into the folder where the Git commands should be executed.

### Explanation by part

| Part | Meaning |
|---|---|
| `cd` | Change directory. |
| `Documents/orion-engineering-labs` | The folder path to enter. |

### Why this matters

Git commands affect the folder where they are executed. If the intern runs Git commands in the wrong folder, the wrong files may be tracked.

### How to validate

Run this in Git Bash or macOS/Linux terminal:

```bash
pwd
```

On Windows Command Prompt, use:

```cmd
cd
```

The terminal should show that the current folder is `orion-engineering-labs`.

### Common mistake

Running `git init` from `Documents` instead of the project folder. That would create a Git repository around too many unrelated files.

### Intern explanation

```text
I used cd to move the terminal into my ORION project folder so Git would track the correct files.
```

## 17. Command 2 — Initialize the local Git repository

```bash
git init
```

### What it means

This command turns the current folder into a Git repository.

Before this command, the folder is just a regular folder. After this command, Git can track changes inside it.

### Explanation by part

| Part | Meaning |
|---|---|
| `git` | Uses the Git version control system. |
| `init` | Initializes a new local Git repository. |

### What happens behind the scenes

Git creates a hidden folder named:

```text
.git
```

That hidden `.git` folder stores the repository history, configuration, branches, and internal Git metadata.

### Expected result

The terminal may show something like:

```text
Initialized empty Git repository in .../orion-engineering-labs/.git/
```

### How to validate

Run:

```bash
git status
```

Expected result:

```text
On branch main
No commits yet
```

or:

```text
On branch master
No commits yet
```

Depending on Git configuration.

### Common mistakes

| Mistake | Consequence |
|---|---|
| Running `git init` in the wrong folder | Git tracks the wrong project. |
| Running `git init` multiple times | Usually harmless, but it may confuse beginners. |
| Deleting the `.git` folder | The Git history is removed. |

### Recommended evidence if Git is new

```text
evidence/git_status_after_init.png
```

### Intern explanation

```text
I used git init to turn my Week 01 project folder into a local Git repository so Git could begin tracking my project files.
```

## 18. Command 3 — Check repository status

```bash
git status
```

### What it means

This command shows the current state of the repository.

It tells the intern:

- what files are untracked,
- what files are modified,
- what files are staged,
- what branch they are on,
- whether there is anything to commit.

### Explanation by part

| Part | Meaning |
|---|---|
| `git` | Uses Git. |
| `status` | Shows the current repository state. |

### Expected result before adding files

If files already exist, Git may show:

```text
Untracked files:
  README.md
  week_01_electrical_foundations/
```

### Important vocabulary

| Term | Meaning |
|---|---|
| Untracked | Git sees the file, but it is not yet included in version control. |
| Modified | Git already tracks the file, but it has changed. |
| Staged | The file is prepared for the next commit. |
| Commit | A saved checkpoint of staged changes. |

### Why this command is important

The intern should run `git status` frequently. It is the safest way to understand what Git sees before making a commit.

### Intern rule

Before every commit, run:

```bash
git status
```

### Intern explanation

```text
I used git status to inspect the repository state before staging or committing changes.
```

## 19. Command 4 — Stage all files

```bash
git add .
```

### What it means

This command prepares all current files and folders in the project for the next commit.

It does not create the commit yet. It only places files into the staging area.

### Explanation by part

| Part | Meaning |
|---|---|
| `git` | Uses Git. |
| `add` | Adds files to the staging area. |
| `.` | Means everything in the current folder and below. |

### What is the staging area?

The staging area is like a preparation table.

Files are not committed immediately. First, the intern chooses which files should be included. `git add .` tells Git:

```text
Prepare all current project changes for the next saved checkpoint.
```

### Expected result

Usually, Git does not print anything when this works successfully. That silence is normal.

### How to validate

Run:

```bash
git status
```

Expected result:

```text
Changes to be committed:
  new file: README.md
  new file: week_01_electrical_foundations/weekly_report.md
```

### Common mistakes

| Mistake | Consequence |
|---|---|
| Running `git add .` from the wrong folder | It may stage files that do not belong to the project. |
| Forgetting to run `git add` | The commit may not include the intended files. |
| Adding temporary files | Unwanted files may enter the repository. |

### Important note

For Week 01, `git add .` is acceptable because the repository is small.

Later, interns should learn how to stage specific files:

```bash
git add README.md
git add week_01_electrical_foundations/code/led_status_controller/led_status_controller.ino
```

### Recommended evidence if Git is new

```text
evidence/git_status_after_add.png
```

### Intern explanation

```text
I used git add . to stage all Week 01 files so they would be included in the next commit.
```

## 20. Command 5 — Commit the staged files

```bash
git commit -m "Create Week 01 repository structure"
```

### What it means

This command creates a saved checkpoint in Git history.

The checkpoint includes all files that were staged with `git add`.

### Explanation by part

| Part | Meaning |
|---|---|
| `git` | Uses Git. |
| `commit` | Creates a saved checkpoint. |
| `-m` | Allows the commit message to be written directly in the command. |
| `"Create Week 01 repository structure"` | The commit message explaining what changed. |

### What is a commit?

A commit is a recorded version of the project at a specific moment.

A good commit answers:

```text
What changed?
Why is this checkpoint meaningful?
```

### Why this commit message is good

```text
Create Week 01 repository structure
```

This is good because it tells the reviewer that this commit created the initial project organization.

### Weak alternatives

```text
update
stuff
final
changes
new
```

These are weak because they do not explain what changed.

### Expected result

The terminal may show something like:

```text
[main abc1234] Create Week 01 repository structure
 7 files changed, 120 insertions(+)
 create mode 100 README.md
 create mode 100 week_01_electrical_foundations/weekly_report.md
```

### How to validate

Run:

```bash
git log --oneline
```

Expected result:

```text
abc1234 Create Week 01 repository structure
```

### Common mistakes

| Mistake | Consequence |
|---|---|
| Committing with vague messages | The history becomes hard to understand. |
| Committing too much at once | Reviewers cannot see the project evolution. |
| Forgetting to stage files before committing | The commit may not include the intended files. |
| Writing messages like `final` | The commit history loses professional value. |

### Recommended evidence if Git is new

```text
evidence/git_log_after_first_commit.png
```

### Intern explanation

```text
I created a commit to save the initial Week 01 folder structure as a meaningful checkpoint in the project history.
```

## 21. Command 6 — Rename the main branch

```bash
git branch -M main
```

### What it means

This command renames the current branch to `main`.

### Explanation by part

| Part | Meaning |
|---|---|
| `git` | Uses Git. |
| `branch` | Works with Git branches. |
| `-M` | Renames the current branch, forcing the rename if needed. |
| `main` | The new branch name. |

### Why this matters

Many GitHub repositories use `main` as the default branch name.

Some local Git installations may start with a branch named `master`. This command standardizes the project to use `main`.

### Expected result

Usually, Git does not print anything if the command works.

### How to validate

Run:

```bash
git branch
```

Expected result:

```text
* main
```

The asterisk means the intern is currently on that branch.

### Common mistakes

| Mistake | Consequence |
|---|---|
| Skipping this step when local branch is `master` but GitHub expects `main` | Push confusion may occur. |
| Not knowing what branch you are on | Intern may push to an unexpected branch later. |

### Intern explanation

```text
I used git branch -M main to make sure my local branch name matched the standard main branch used on GitHub.
```

## 22. Command 7 — Connect local Git to GitHub

```bash
git remote add origin <repository-url>
```

Example:

```bash
git remote add origin https://github.com/intern-name/orion-engineering-labs.git
```

### What it means

This command connects the local repository on the intern's computer to the online GitHub repository.

### Explanation by part

| Part | Meaning |
|---|---|
| `git` | Uses Git. |
| `remote` | Works with online repository connections. |
| `add` | Adds a new remote connection. |
| `origin` | Common nickname for the main remote repository. |
| `<repository-url>` | The GitHub repository URL. |

### What is a remote?

A remote is the online version of the repository.

The local repository lives on the intern's computer. The remote repository lives on GitHub.

### Why `origin`?

`origin` is the standard nickname for the main online repository. It is not magic. It is just a conventional name.

### Expected result

Usually, Git does not print anything if it works.

### How to validate

Run:

```bash
git remote -v
```

Expected result:

```text
origin  https://github.com/intern-name/orion-engineering-labs.git (fetch)
origin  https://github.com/intern-name/orion-engineering-labs.git (push)
```

### Common mistakes

| Mistake | Consequence |
|---|---|
| Using the wrong URL | Push goes to the wrong repository or fails. |
| Forgetting this command | `git push` does not know where to upload. |
| Adding remote twice | Git may say `remote origin already exists`. |

### If remote already exists

Check it:

```bash
git remote -v
```

If it is wrong, replace it:

```bash
git remote set-url origin https://github.com/intern-name/orion-engineering-labs.git
```

### Intern explanation

```text
I used git remote add origin to connect my local project folder to my GitHub repository online.
```

## 23. Command 8 — Push the first commit to GitHub

```bash
git push -u origin main
```

### What it means

This command uploads the local commits to the GitHub repository.

Because this is the first push, it also sets the upstream connection between the local `main` branch and the GitHub `main` branch.

### Explanation by part

| Part | Meaning |
|---|---|
| `git` | Uses Git. |
| `push` | Uploads local commits to a remote repository. |
| `-u` | Sets the upstream tracking relationship. |
| `origin` | The remote repository nickname. |
| `main` | The branch being uploaded. |

### What does upstream mean?

Upstream means Git remembers which online branch matches the local branch.

After this command, future pushes can usually be done with:

```bash
git push
```

Instead of:

```bash
git push origin main
```

### Expected result

The terminal may show upload progress and then something like:

```text
branch 'main' set up to track 'origin/main'
```

### How to validate

1. Open GitHub in the browser.
2. Open the `orion-engineering-labs` repository.
3. Confirm the Week 01 files are visible.
4. Confirm the commit message appears in the commit history.

Also run:

```bash
git status
```

Expected result:

```text
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```

### Common mistakes

| Mistake | Consequence |
|---|---|
| Running `git push` before adding a remote | Git does not know where to upload. |
| Using the wrong branch name | Push may fail or create an unexpected branch. |
| Not authenticating with GitHub | GitHub may reject the push. |
| Creating README online and locally | Push may be rejected due to remote changes. |

### Recommended evidence if Git is new

```text
evidence/github_repository_online.png
```

### Intern explanation

```text
I used git push -u origin main to upload my first local commit to GitHub and connect my local main branch to the online main branch.
```

## 24. Command 9 — Push future changes

After the first push, the normal workflow becomes:

```bash
git status
git add .
git commit -m "Add LED status controller Arduino code"
git push
```

### What each line does

| Command | Purpose |
|---|---|
| `git status` | Check what changed before saving. |
| `git add .` | Stage the changed files. |
| `git commit -m "..."` | Save a meaningful checkpoint. |
| `git push` | Upload the checkpoint to GitHub. |

### Why `git push` works now

Because `git push -u origin main` already connected the local branch to the GitHub branch.

### Intern rule

Never commit blindly.

Before every commit, ask:

```text
What changed?
Why does this change deserve a checkpoint?
Is the commit message clear?
Did I verify the result?
```

## 25. Full first-time command sequence

This is the correct first-time sequence:

```bash
git --version
cd Documents/orion-engineering-labs
git init
git status
git add .
git status
git commit -m "Create Week 01 repository structure"
git branch -M main
git remote add origin https://github.com/intern-name/orion-engineering-labs.git
git remote -v
git push -u origin main
git status
git log --oneline
```

## 26. Full repeated workflow after setup

After the first upload, use this repeated workflow:

```bash
git status
git add .
git status
git commit -m "Add LED resistor calculation notes"
git push
git status
git log --oneline
```

## 27. Optional Git command log

If Git is new or the mentor wants command-by-command process evidence, the intern should create:

```text
docs/git_command_log.md
```

Use this table:

```markdown
# Git Command Log — Week 01

| Command | Why I Used It | What Happened | How I Verified It |
|---|---|---|---|
| `git --version` | To confirm Git was installed | Git displayed the installed version | I saved a screenshot |
| `git init` | To make my project folder a Git repository | Git created the local repository | `git status` worked |
| `git add .` | To stage my files | Files moved to staging | `git status` showed changes to be committed |
| `git commit -m "Create Week 01 repository structure"` | To save my first checkpoint | Git created a commit | `git log --oneline` showed the commit |
| `git branch -M main` | To standardize the branch name | The branch became main | `git branch` showed `* main` |
| `git remote add origin ...` | To connect local Git to GitHub | Remote connection was added | `git remote -v` showed origin |
| `git push -u origin main` | To upload my commit to GitHub | Files appeared online | I reviewed the repo in GitHub |
```

## 28. Recommended Git onboarding evidence files

These files are recommended when the intern is learning Git for the first time or when a mentor wants explicit setup proof. They are not part of the minimum Week 01 baseline if the commit history and repository review already show competent Git use.

```text
evidence/git_version_check.png
evidence/git_status_after_init.png
evidence/git_status_after_add.png
evidence/git_log_after_first_commit.png
evidence/github_repository_online.png
docs/git_command_log.md
docs/git_commit_history.md
```

## 29. Commit history guidance

Use `03 templates/git_commit_history_template.md` if the intern needs a structured starting point for documenting the repository history.

Good Week 01 commit history:

```text
Commit 1: Create Week 01 repository structure
Commit 2: Add LED resistor calculation notes
Commit 3: Add LED status controller Arduino code
Commit 4: Add circuit diagram and breadboard evidence
Commit 5: Add test log, measurements, and weekly report
```

Weak commit history:

```text
Commit 1: final
```

The weak version hides the process. The strong version shows progress.

Weak commit messages:

```text
update
stuff
final
changes
fixed things
```

Strong commit messages:

```text
Create Week 01 folder structure
Add Ohm’s Law resistor calculation
Add first LED blink Arduino sketch
Add second LED timing behavior
Add voltage measurement test results
Add troubleshooting notes for reversed LED
```

A good commit message should answer:

```text
What changed?
Why does this change matter?
```

## 30. Practice ladder

### Level 1 — Easy

Create a GitHub repository named:

```text
orion-engineering-labs
```

Create one folder:

```text
week_01_electrical_foundations
```

Create one file:

```text
README.md
```

The README must include:

```text
Project name
Intern name
Week number
One-sentence project purpose
```

### Level 2 — Intermediate

Create the full Week 01 repository structure.

Write one sentence in the README explaining the purpose of each folder.

### Level 3 — Advanced

Add meaningful placeholder files and make at least three meaningful commits:

```text
Create Week 01 repository structure
Add Week 01 documentation placeholders
Add initial concept notes and test log
```

Then open GitHub online and verify that the files appear correctly.

### Level 4 — Expert

Ask another person to open your repository without explanation. They must answer:

1. What is this project?
2. What was built?
3. Where is the code?
4. Where is the circuit diagram?
5. Where are the measurements?
6. What tests were performed?
7. What problems occurred?
8. What did the intern learn?
9. What changed between commits?
10. What evidence proves the project was completed?

If they cannot answer, improve the repository.

## 31. Common mistakes

Common beginner mistakes include:

1. Creating the repository but not pushing files.
2. Uploading only code without documentation.
3. Writing vague commit messages.
4. Saving evidence outside the repository.
5. Not checking GitHub after pushing.
6. Mixing all weeks in one folder.
7. Not including README files.
8. Uploading temporary or duplicate files.
9. Using file names that do not explain the content.
10. Waiting until the end of the week to commit everything.
11. Running Git commands from the wrong folder.
12. Running `git push` before configuring the remote.
13. Not knowing whether the branch is `main` or `master`.

## 32. Consequences of poor use

Poor GitHub practice can make good work look weak.

If files are missing, names are unclear, commits are meaningless, and evidence is scattered, reviewers may assume the intern lacks professional discipline.

In engineering, undocumented work creates risk. If another person cannot understand what changed, reproduce the result, or locate the evidence, then the project becomes harder to trust.

Poor repository discipline can cause:

- Lost decisions.
- Duplicated work.
- Confusion during reviews.
- Weak interview conversations.
- Difficulty proving what was actually completed.
- Difficulty recovering earlier versions of the project.

## 33. Professional responsibility

A clean repository is a form of respect.

It respects:

- The mentor's time.
- The reviewer's attention.
- The future teammate who may need to continue the work.
- The intern's own future self.

Engineering is not only about making something work once. It is about making work understandable, reviewable, and trustworthy.

## 34. Validation checklist

Before submitting, verify:

```text
[ ] The repository opens correctly on GitHub.
[ ] The Week 01 folder exists.
[ ] README.md explains the project.
[ ] Code is saved in the code folder.
[ ] Diagrams are saved in the diagrams folder.
[ ] Evidence is saved in the evidence folder.
[ ] Test logs are saved in the test_logs folder.
[ ] Weekly report is complete.
[ ] Commit messages are meaningful.
[ ] Git command log is complete.
[ ] Another person can understand the project without verbal explanation.
```

## 35. Mentor checkpoint questions

The mentor should ask:

1. Show me where you ran `git init`.
2. What does `git add .` do?
3. What is the difference between `git add` and `git commit`?
4. What does the commit message explain?
5. What does `origin` mean?
6. Why did you use `git push -u origin main` the first time?
7. Why can you use only `git push` later?
8. How did you verify the repository uploaded correctly?
9. What evidence proves your GitHub workflow?
10. What would you improve in your repository structure next time?

If the intern cannot answer, the GitHub module is not complete.

## 36. Tool assistance disclosure

If the intern used ChatGPT, GitHub Desktop, Copilot, tutorials, or any other tool, document it here.

| Tool Used | What It Helped With | What I Personally Verified |
|---|---|---|
| ChatGPT | Helped explain Git commands | I verified the repository structure and commit history |
| GitHub Desktop | Helped commit and push files | I reviewed changed files before committing |

## 37. Reflection question

Answer in 4–6 sentences:

How does GitHub help turn intern work into professional engineering evidence?

## 38. Interview explanation

> “I used GitHub as my engineering project record. I organized the lab into code, diagrams, evidence, test logs, and reports. I made meaningful commits so a mentor could see how the project evolved. I also documented the Git commands I used, what each command did, and how I verified that the repository was correct.”

## 39. Small anecdote

Many beginners think GitHub is only for code. In real projects, GitHub often becomes the project memory.

Months later, someone may ask, “Why did we change this value?” A good commit history can answer that question.

A bad commit history says, “I don’t know, maybe Tuesday happened.”

Tuesday is not an engineering explanation.
