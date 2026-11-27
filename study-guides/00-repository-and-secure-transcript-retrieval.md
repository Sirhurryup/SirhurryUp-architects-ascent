# Architect's Ascent | Study Guide 00
## Repository initialization and secure transcript retrieval
**Date:** November 27, 2026

## Learning objectives
I can initialize a Git repository, connect an SSH remote, isolate Python dependencies, retrieve subtitles, diagnose certificate trust failures, and verify that third-party material stays out of Git.

## 1. Repository foundation
From my Projects directory:
```bash
mkdir SirhurryUp-architects-ascent
cd SirhurryUp-architects-ascent
git init -b main
mkdir -p research/transcripts
touch README.md .gitignore
```
`mkdir -p` creates missing parent directories. `git init -b main` initializes local version control. I created a README describing the mission and delivery standard.

Important `.gitignore` entries:
```gitignore
.DS_Store
.venv/
__pycache__/
*.pyc
.env
.env.*
!.env.example
research/transcripts/
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfplan
crash.log
```
Keep `.terraform.lock.hcl` tracked when Terraform is introduced. Ignore rules do not remove already tracked files or protect secrets that were previously committed.

```bash
git check-ignore -v research/transcripts/
git add README.md .gitignore
git diff --cached --stat
git commit -m "Initialize Architect's Ascent repository"
```
My initial commit was `c667792`. I created an empty public GitHub repository and connected it using my existing SSH authentication:
```bash
git remote add origin git@github.com:Sirhurryup/SirhurryUp-architects-ascent.git
git remote -v
git push -u origin main
git status
```
`-u` establishes the upstream branch. These initialization commands are historical; do not rerun them in an already initialized repository.

## 2. Python environment and dependencies
From the repository root:
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade yt-dlp
yt-dlp --version
cd research/transcripts
```
A virtual environment isolates project dependencies. `python -m pip` uses pip associated with the selected interpreter. `yt-dlp` is a command-line media retrieval tool; Homebrew is not required for this workflow.

## 3. Failure, diagnosis, remediation and validation
Observed error: `SSL: CERTIFICATE_VERIFY_FAILED` / `unable to get local issuer certificate`. The HTTPS client could not establish a trusted certificate chain. The exact underlying system configuration was not independently established.

I installed a CA bundle and configured the current shell to use it:
```bash
python -m pip install --upgrade certifi
python -m certifi
export SSL_CERT_FILE="$(python -m certifi)"
```
`$(...)` substitutes command output. `export` makes a variable available to child processes. `certifi` supplies trusted CA certificates. TLS verification authenticates the remote endpoint through certificate validation; it should not be disabled as a routine workaround. This export is session-scoped, but deactivating the virtual environment does not necessarily unset it. Use `unset SSL_CERT_FILE` afterward if it was not previously set; otherwise restore its previous value.

I tested metadata retrieval before repeating the full operation:
```bash
yt-dlp --flat-playlist --skip-download \
  'https://www.youtube.com/playlist?list=PL0azhNeBK66JDuqxOeHtIwzQS29iC8yyc'
```
Evidence: four playlist items returned successfully. This validated the remediation for this connection, not the exact root cause.

## 4. Retrieve subtitles only
```bash
yt-dlp \
  --skip-download \
  --write-subs \
  --write-auto-subs \
  --sub-langs 'en' \
  --sub-format vtt \
  --sleep-subtitles 5 \
  -o '%(playlist_index)s-%(title)s.%(ext)s' \
  'https://www.youtube.com/playlist?list=PL0azhNeBK66JDuqxOeHtIwzQS29iC8yyc'
ls -lh
```
`--skip-download` skips video media; subtitle flags request manual and automatic captions; `--sub-langs` selects English; `--sub-format` prefers VTT; `--sleep-subtitles` delays subtitle requests; `-o` defines the output naming template. VTT is a timestamped caption format. Automatic captions can contain errors. Retrieval depends on availability and provider restrictions; respect applicable rights and terms. Do not publish the downloaded transcripts.

Observed evidence: four English VTT files, approximately 1.7, 1.4, 1.2 and 1.2 MB. All four were uploaded for coaching review.

```bash
cd ../..
deactivate
git status
git check-ignore -v research/transcripts/ .venv/
```
Final post-download Git status still needs confirmation. Expected: clean working tree before adding this guide.

## 5. Independent practice
1. Explain why an isolated Python environment is useful.
2. Explain why `git check -ignore` failed and give the correct command.
3. A Python HTTPS request fails certificate verification. What do you investigate before retrying?
4. How would you test playlist access without downloading video or subtitles?
5. How do you verify a transcript directory is ignored? What if a transcript was already tracked?
6. What does `git push -u origin main` accomplish?
7. Reproduce the subtitle retrieval in a new authorized practice workspace without copying commands blindly.

## 6. Answer key
1. It separates dependencies from system Python and other projects, reducing conflicts. Record versions for stronger reproducibility.
2. `check-ignore` is one subcommand: `git check-ignore -v research/transcripts/`.
3. Inspect the interpreter, CA paths, trust bundle and possible network interception. Use a trusted CA bundle, preserve verification, and test a small request first. Do not assume all TLS failures have the same cause.
4. Use `yt-dlp --flat-playlist --skip-download URL`.
5. Use `git check-ignore -v` and inspect `git status` and `git ls-files`. Ignore rules do not untrack existing files; review before using `git rm --cached` and assess any prior publication.
6. Pushes local main to origin and establishes its upstream tracking relationship.
7. Create the workspace, protect private files, activate a venv, install dependencies, validate connectivity, retrieve captions, verify output, and check Git status. Explain each step and preserve evidence.

## Engineering takeaway
WHY → ACTION → EVIDENCE → VERIFY → NEXT.
I resolved a trust failure without bypassing the security control, tested the smallest useful operation first, and separated third-party research from public portfolio material.

**Pace and purpose.**
