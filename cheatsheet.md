# My Git cheat sheet (in my own words, add as I learn)

## Setup
- `git --version`: check Git is installed
- `git config --global user.name "Rishabh Mishra"`
- `git config --global user.email "Rishabhbuildz@gmail.com"`

## Daily loop (the big 4)
- `git init`: start tracking the current folder
- `git status`: inspect the current state
- `git add <file>` (or `git add .`): stage changes
- `git commit -m "message"`: record the staged changes locally

## Looking back
- `git log`: show all commits (checkpoints)
- `git log --oneline`: small, concise view

## Undo
- `git restore --staged <file>`: take a file out of staging (example: `index.css`)

## Branches
- `git branch ui`: create a branch called ui
- `git switch ui`: move onto it
- `git merge ui`: merge ui into the branch I am on (switch to main first)
- `git branch -d ui`: delete the branch after merging

## GitHub
- `git push`: send commits to the remote repository
- `git clone <url>`: bring a remote repository to my machine

## Files
- `.gitignore`: files Git should not track
- `.gitkeep`: keeps an empty folder in the repo
