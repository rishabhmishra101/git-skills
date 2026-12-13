# Git basics (from my notebook, 13 Dec 2026)

## Version control
- **Centralised:** the whole history lives on one server.
- **Distributed (Git):** every developer has a full copy of the project and its history. Changes are saved locally first, then pushed to a remote repository.

## Git vs GitHub
| Git | GitHub |
|---|---|
| Software (distributed version control), made by Linus Torvalds in 2005 | Online platform for hosting Git repositories and collaborating on projects |
| Runs locally | Primarily cloud hosted |
| Tracks project history | Hosts Git repositories |

Git tracks a folder by turning it into a repository.

## The picture
- A remote repository (the main server) is connected to many local repositories.
- Each local repository has a working copy (the files on my workstation).

## Workflow
working directory (untracked and modified files)
-> `git add` -> staging area (files prepared for commit)
-> `git commit` -> local repository (history on my machine)
-> `git push` -> remote repository (shared history)

`git clone` brings a remote repository down to my machine.

## Three ways to use Git
1. Command line (CLI): Git commands directly in the terminal. This is the one I use.
2. VS Code
3. GitHub Desktop

## Git for a single user
1. Go to the folder I want to track.
2. `git init`

## Branching
- A branch is a copy of the main branch. A feature branch is a copy of the existing main branch where I work on one feature.
- Then I merge it back into main.

## .gitignore and .gitkeep
- `.gitignore`: a list of files Git should not track.
- `.gitkeep`: an empty file so Git keeps an otherwise empty folder.

## Check later / questions
- Does `.gitignore` really protect secret files? (It only stops untracked files from being added. If a secret was already committed, it stays in history.)
- Before `git merge ui`, which branch should I be on? (main, the branch I want to merge into.)
