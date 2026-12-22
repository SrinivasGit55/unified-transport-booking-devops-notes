# Source Control, File Transfer, and EC2 Clone — 19 December 2026

**Sources:** `Unified_Transport_Booking_Applica-10.txt` and `Unified_Transport_Booking_Applica-11.txt`

The first Git export ends at an unresolved README merge conflict. The later continuation records the conflict resolution, successful push, and EC2 clone. EC2 public/private addresses, hostnames, local account and device identifiers, personal Git email, and private-key filenames are redacted; no private key material is included. Redaction placeholders in the SCP command must be replaced with actual values locally before use.

---

# Unified Transport Booking Application
## File Transfer Operations – 19 December 2026

### 1. Objective

Prepare the Unified Transport Booking Application project ZIP file and transfer it to the Ubuntu EC2 instance for further validation and DevOps practice.

### 2. Project ZIP creation

The initial project package was generated.

**Archive name:**
`unified-transport-booking-application.zip`

**Archive size:** 23,839 bytes

**Generated contents:** 35 files.

Main components:
- Java Bus Booking REST API
- Python Train Booking REST API
- HTML/CSS/JavaScript frontend
- React frontend
- NGINX API Gateway configuration
- MySQL initialization script
- PostgreSQL initialization script
- JUnit and pytest tests
- README and documentation

### 3. Downloaded ZIP verification

Opened Windows PowerShell and executed:

```powershell
Get-ChildItem "$env:USERPROFILE\Downloads\unified-transport-booking-application.zip"
```

Result:
- File found successfully.
- Location: `C:\Users\<WINDOWS_USER>\Downloads`
- Size: 23,839 bytes.

### 4. PEM key verification

Initially checked Downloads for PEM files:

```powershell
Get-ChildItem "$env:USERPROFILE\Downloads\*.pem"
```

No PEM files were found.

Then checked the Desktop:

```powershell
Get-ChildItem "$env:USERPROFILE\Desktop\*.pem"
```

Two files were found:

1. `[SSH private-key file]`
2. `[SSH private-key file]`

### 5. Identified the EC2 SSH key

Opened MobaXterm and inspected the saved SSH session.

Navigated to:

`Edit session → Advanced SSH settings → Use private key`

Confirmed that the selected key was:

`[SSH private-key file]`

The key is located at:

`C:\Users\<WINDOWS_USER>\Desktop\[SSH private-key file]`

The private key was not shared.

### 6. SCP transfer command prepared

The following command was provided in PowerShell:

```powershell
scp -i "$env:USERPROFILE\Desktop\[SSH private-key file]" "$env:USERPROFILE\Downloads\unified-transport-booking-application.zip" ubuntu@[EC2 public IP redacted]:/home/ubuntu/
```

Command explanation:

| Option | Purpose |
|---|---|
| `scp` | Secure file transfer |
| `-i` | Specifies the SSH private key |
| `[SSH private-key file]` | EC2 authentication key |
| First path | Source ZIP file |
| `ubuntu@[EC2 public IP redacted]` | EC2 username and public IP |
| `/home/ubuntu/` | Destination directory |

**Note:** The execution result of this SCP command has not yet been confirmed.

### 7. Latest terminal verification

The following terminal session was shown:

```bash
[LOCAL_USER]@[LOCAL_HOST_REDACTED]:~$ cd github/
[LOCAL_USER]@[LOCAL_HOST_REDACTED]:~/github$ ll
```

Output:

```text
total 32
drwxr-xr-x 2 lenovo lenovo  4096 Dec 19 07:31 ./
drwxr-x--- 6 lenovo lenovo  4096 Dec 19 07:29 ../
-rwxr-xr-x 1 lenovo lenovo 23839 Dec 19 07:31 unified-transport-booking-appl
```

This confirms that a file of 23,839 bytes exists in the local `~/github` directory.

The displayed filename is truncated. Its exact name and whether it is the EC2 copy still need confirmation.

### 8. Current progress

| Operation | Status |
|---|---|
| Generate project ZIP | Completed |
| Download ZIP to Windows | Completed |
| Verify ZIP file | Completed |
| Locate PEM files | Completed |
| Identify MobaXterm SSH key | Completed |
| Prepare SCP command | Completed |
| Verify local `~/github` file | Completed |
| Confirm ZIP on EC2 | Pending |
| Extract project on EC2 | Pending |
| Validate Java application | Pending |
| Validate Python application | Pending |
| Test REST APIs | Pending |

### 9. Next operations

Once the EC2 transfer is confirmed:

1. Verify the ZIP in `/home/ubuntu/`.
2. Inspect the archive contents.
3. Extract into a new project directory.
4. Preserve the existing practice project.
5. Validate the Java build and tests.
6. Validate the Python build and tests.
7. Start both REST APIs.
8. Test NGINX routing.
9. Finalize the GitHub-ready repository.

### Important learning points

- SCP transfers files securely over SSH.
- The `-i` option identifies the private key used for authentication.
- MobaXterm can use an existing SSH key for its saved sessions.
- Windows PowerShell and Linux terminals use different path formats.
- A file existing on a local Linux machine does not automatically mean it exists on EC2.
- Always verify the destination after transferring files.

---

# Unified Transport Booking Application
## Git and GitHub Practice – Operations Log

**Working environment:** Ubuntu 24.04.5 LTS (WSL)<br>
**Local project directory:** `/home/<LOCAL_USER>/github/unified-transport-booking-application`<br>
**GitHub repository:** https://github.com/SrinivasGit55/unified-transport-booking-application.git

---

## 1. Project Directory Verification

Navigated to the project directory:

```bash
cd ~/github/unified-transport-booking-application
```

Verified the project structure:

```bash
ls -la
```

The following folders and files were present:

```text
.gitignore
README.md
api-gateway/
backend/
databases/
documentation/
frontend/
testing/
```

Verified the Java project structure:

```bash
ls -R backend/bus-booking-java
```

This confirmed that the Java source-code structure was present.

## 2. Initial Git Repository Mistake

Initially, Git was initialized in the parent directory:

```text
/home/<LOCAL_USER>/github/
```

This was incorrect because the actual project repository should be:

```text
/home/<LOCAL_USER>/github/unified-transport-booking-application/
```

An initial commit was created in the parent repository:

```text
6bf29f9
```

We identified the mistake before pushing to GitHub.

**Learning:** Always verify the Git repository root before running Git commands.

## 3. Initialize Git in the Correct Project Directory

Moved into the correct project directory and initialized Git:

```bash
git init
```

Output:

```text
Initialized empty Git repository in
/home/<LOCAL_USER>/github/unified-transport-booking-application/.git/
```

Verified the repository root:

```bash
git rev-parse --show-toplevel
```

Output:

```text
/home/<LOCAL_USER>/github/unified-transport-booking-application
```

**Result:** Git was correctly initialized inside the application directory.

## 4. Stage Project Files

Executed:

```bash
git add .
```

This staged the project files for the initial commit.

Checked the status:

```bash
git status
```

The project files were displayed as staged files.

**Result:** All 35 project files were staged.

## 5. Create the Initial Local Commit

Executed:

```bash
git commit -m "Initial commit: Unified Transport Booking Application"
```

Output:

```text
[master (root-commit) e9e09cc]
Initial commit: Unified Transport Booking Application

35 files changed, 1072 insertions(+)
```

Important details:

- Local branch: `master`
- Commit ID: `e9e09cc`
- Files committed: 35
- Insertions: 1072

**Result:** The application source code was committed successfully in the correct local repository.

## 6. Configure Git Identity

Verified the Git identity:

```bash
git config --global --list
```

Relevant configuration:

```text
user.email=[redacted Git author email]
user.name=SrinivasGit55
```

This information is used by Git when creating commits.

## 7. Connect the Local Repository to GitHub

Added the GitHub repository as the remote:

```bash
git remote add origin https://github.com/SrinivasGit55/unified-transport-booking-application.git
```

Verified the remote:

```bash
git remote -v
```

Output:

```text
origin  https://github.com/SrinivasGit55/unified-transport-booking-application.git (fetch)
origin  https://github.com/SrinivasGit55/unified-transport-booking-application.git (push)
```

**Result:** The local repository was connected to GitHub.

## 8. Verify the Local Branch

Executed:

```bash
git branch
```

Output:

```text
* master
```

The local branch was named `master`.

## 9. Check Existing GitHub Branches

Executed:

```bash
git ls-remote --heads origin
```

Output:

```text
572f7f6d4ef487d57481fa094fd0cda3792d5c8c refs/heads/main
```

**Observation:** GitHub already contained a `main` branch.

This meant that the local repository and GitHub repository each had an independent initial commit.

## 10. Fetch Remote GitHub History

Executed:

```bash
git fetch origin
```

Output:

```text
From https://github.com/SrinivasGit55/unified-transport-booking-application
 * [new branch] main -> origin/main
```

**Result:** The remote `main` branch information was downloaded into the local repository.

Important distinction:

- `git fetch` downloads remote history.
- It does not automatically merge that history into the current branch.

## 11. Compare Local and Remote Commit Histories

Executed:

```bash
git log --oneline --all --graph --decorate
```

Output:

```text
* e9e09cc (HEAD -> master) Initial commit: Unified Transport Booking Application
* 572f7f6 (origin/main) Initial commit
```

We identified two independent histories:

| Repository | Branch | Commit |
|---|---|---|
| Local | master | e9e09cc |
| GitHub | main | 572f7f6 |

These commits did not share a common parent.

**Learning:** Git considers these unrelated histories because each repository was initialized independently.

## 12. Attempt to Merge the Two Histories

Executed:

```bash
git merge origin/main --allow-unrelated-histories
```

Actual output:

```text
Auto-merging README.md
CONFLICT (add/add): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

### Why did this happen?

Both repositories contained a file named:

```text
README.md
```

The local project had its own README, and GitHub already had a README.

Because both files were independently added, Git could not automatically decide which content to retain.

This is called an **add/add merge conflict**.

### Current status

The merge is not yet completed.

The README conflict must be resolved, and the merge must be committed before pushing.

Do not force-push or delete either repository's history.

---

# Current Git Repository Status

| Item | Current value |
|---|---|
| Local directory | `/home/<LOCAL_USER>/github/unified-transport-booking-application` |
| Git repository | Correctly initialized |
| Local branch | `master` |
| Local commit | `e9e09cc` |
| Remote branch | `origin/main` |
| Remote commit | `572f7f6` |
| Remote URL | GitHub unified-transport-booking-application |
| Project files committed | 35 |
| Merge status | In progress |
| Conflict file | `README.md` |
| Push status | Not yet completed |

# Next Operations – Pending

We will continue one command at a time.

### Operation 13: Check merge status

Next command:

```bash
git status
```

Purpose:
- Identify the conflicted file.
- Confirm that Git is waiting for conflict resolution.
- Check whether any other files have conflicts.

### Operation 14: Inspect README conflict

After checking the status, inspect:

```bash
cat README.md
```

We will examine the conflict markers: `<<<<<<< HEAD`, `=======`, and `>>>>>>> origin/main`, which separate the local and GitHub README contents.

We will preserve the useful project documentation and resolve the conflict.

### Operation 15: Stage the resolved README

After editing and saving the README:

```bash
git add README.md
```

### Operation 16: Complete the merge

```bash
git commit -m "Merge GitHub main history with application project"
```

### Operation 17: Rename the local branch

After verifying the merge:

```bash
git branch -M main
```

### Operation 18: Push the application to GitHub

```bash
git push -u origin main
```

### Operation 19: Verify the push

```bash
git status
```

We expect the working tree to be clean after a successful push.

---

# Important Git Concepts Practised

| Command | What we learned |
|---|---|
| `git init` | Initialize a Git repository |
| `git rev-parse --show-toplevel` | Find the repository root |
| `git add .` | Stage project files |
| `git status` | Check working-tree and staging status |
| `git commit` | Save a snapshot in local Git history |
| `git config --global` | Configure Git identity |
| `git remote add origin` | Connect a remote repository |
| `git remote -v` | Verify remote URLs |
| `git branch` | Check local branches |
| `git ls-remote --heads origin` | Check remote branches |
| `git fetch origin` | Download remote history |
| `git log --oneline --all --graph --decorate` | Visualize commit history |
| `git merge` | Combine two branches or histories |
| `--allow-unrelated-histories` | Allow merging independent histories |

## Important Learning Points

1. Initialize Git inside the actual project directory.
2. Verify the repository root before staging files.
3. A local Git commit does not automatically appear on GitHub.
4. A remote repository can already contain commits.
5. Fetching and merging are different operations.
6. Git protects existing work by reporting conflicts instead of silently overwriting content.
7. Never use `git push --force` as a shortcut to resolve this type of conflict.
8. Resolve conflicts, commit the merge, and then push.
9. We will install Java, Python, Maven, Node.js, and other build tools on EC2 later, not on WSL.

**Next starting point:** Operation 13 – Run `git status` and share the output.

---

### 9. Complete the Merge

Command:

```bash
git commit -m "Merge GitHub main history with application project"
```

Output:

```text
[master 11cce7b] Merge GitHub main history with application project
```

### 10. Rename the Local Branch

Command:

```bash
git branch -M main
```

Verify:

```bash
git branch
```

Output:

```text
* main
```

### 11. Push the Project to GitHub

Command:

```bash
git push -u origin main
```

Output:

```text
main -> main
branch 'main' set up to track 'origin/main'.
```

The push completed successfully.

### 12. Verify Git Status

Command:

```bash
git status
```

Output:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

**Result:** The project was successfully pushed to GitHub.

---

---

# Part 2: Connect to AWS EC2

### 13. Connect to the EC2 Instance

Connection was established from MobaXterm using:

```bash
ssh -i "[SSH private-key file]" ubuntu@[EC2 public hostname redacted]
```

EC2 details:

| Property | Value |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Username | ubuntu |
| Private IP | [EC2 private IP redacted] |
| Public IP | [EC2 public IP redacted] |
| Region | ap-southeast-2 |

Terminal prompt:

```text
ubuntu@[EC2 private hostname redacted]:~$
```

### 14. Check Available Disk Space

Command:

```bash
df -h /
```

Output:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       6.7G  5.0G  1.7G  75% /
```

Important observation:

- Total disk space: 6.7 GB
- Used space: 5.0 GB
- Available space: 1.7 GB

We must monitor disk usage before installing additional tools.

### 15. Check Existing Packages

Command:

```bash
sudo apt upgrade -y
```

Output:

```text
Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 0
```

This confirmed there were no pending package upgrades at that time.

### 16. Inspect the Home Directory

Command:

```bash
ls -lah ~/
```

We found an existing project directory:

```text
/home/ubuntu/unified-transport-booking
```

Important: This is an older project directory. We decided to preserve it and clone the new project into a separate directory.

### 17. Verify Git Installation on EC2

Command:

```bash
git --version
```

Output:

```text
git version 2.53.0
```

Git was already installed, so no installation was necessary.

### 18. Clone the GitHub Repository

Command:

```bash
git clone https://github.com/SrinivasGit55/unified-transport-booking-application.git
```

Output confirmed successful cloning.

New project location:

```text
/home/ubuntu/unified-transport-booking-application
```

### 19. Verify the Project Directory

Command:

```bash
ls -lah ~/unified-transport-booking-application/
```

The following project directories and files were present:

```text
.git/
.gitignore
README.md
api-gateway/
backend/
databases/
documentation/
frontend/
testing/
```

### 20. Verify the Git Commit on EC2

Command:

```bash
cd ~/unified-transport-booking-application && git log -1 --oneline
```

Output:

```text
11cce7b (HEAD -> main, origin/main, origin/HEAD) Merge GitHub main history with application project
```

This confirmed that EC2 cloned the latest pushed commit.

---

# Part 3: Verify Development Tools on EC2

### 21. Check Java

Command:

```bash
java -version
```

Output:

```text
openjdk version "1.8.0_514"
OpenJDK Runtime Environment
OpenJDK 64-Bit Server VM
```

Installed Java version:

```text
Java 8
```

Decision: Java 8 is sufficient for the project's stated Java requirement. We did not install another JDK.

### 22. Check Maven

Command:

```bash
mvn -version
```

Output:

```text
Apache Maven 3.9.12

Maven home: /usr/share/maven
Java version: 1.8.0_514
```

Installed Maven version:

```text
Maven 3.9.12
```

Maven is already installed and using Java 8.

### 23. Check Python

Command:

```bash
python3 --version
```

Output:

```text
Python 3.14.4
```

The project requires Python 3.12 or later.

Decision: The installed Python version meets the project's stated minimum requirement. We did not install another Python version.

### 24. Check pip

Command:

```bash
python3 -m pip --version
```

Output:

```text
/usr/bin/python3: No module named pip
```

Observation:

Python is installed, but pip is not currently available for the system Python interpreter.

**Status: Not resolved yet.**

We have not installed pip or created a virtual environment.

The next operation will be to check Python virtual environment support and prepare an isolated Python environment before installing project dependencies.

---

# Part 4: Current Environment Summary

| Tool | Installed Version | Status |
|---|---|---|
| Ubuntu | 26.04.1 LTS | Available |
| Git | 2.53.0 | Available |
| Java | 8.0.514 | Available |
| Maven | 3.9.12 | Available |
| Python | 3.14.4 | Available |
| pip | Not available | Pending |
| Python venv | Not checked | Pending |
| Node.js | Not checked | Pending |
| NGINX | Not checked | Pending |
| Docker | Not checked | Pending |

### Important Directories

Old project:

```text
/home/ubuntu/unified-transport-booking
```

New project:

```text
/home/ubuntu/unified-transport-booking-application
```

GitHub repository:

```text
https://github.com/SrinivasGit55/unified-transport-booking-application
```

### Important Learning Points

1. `git init` initializes a local Git repository.
2. `git add` stages files.
3. `git commit` creates a local commit.
4. `git remote add` connects a local repository to a remote repository.
5. `git fetch` downloads remote history.
6. `git merge` combines histories.
7. `--allow-unrelated-histories` permits merging repositories with separate initial histories.
8. Git merge conflicts must be resolved before completing a merge.
9. `git branch -M main` renames the current branch.
10. `git push -u origin main` pushes commits and establishes upstream tracking.
11. `git clone` downloads a remote repository into a new directory.
12. `java -version`, `mvn -version`, and `python3 --version` verify installed development tools.
13. `df -h /` checks available root filesystem space.

---
