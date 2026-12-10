# GitHub routine (for every repo, tracks A to F)

Use the terminal for this. It is also your command line practice.

## One-time setup (once per computer)
```bash
git config --global user.name "S Bhanu Teja"
git config --global user.email "<the email on your GitHub account>"   # must match, or commits won't count
```
Then on GitHub: Settings → Public profile → Contributions → turn on **Include private contributions**.

## One-time setup (once per repo)
```bash
cd ~/code                      # or wherever you keep projects
git clone https://github.com/TheSymbion/ai-glossary.git
cd ai-glossary
# copy the starter files (README.md, ROADMAP.md, TEMPLATE.md, terms/, reviews/) into this folder
git add .
git commit -m "Set up glossary structure"
git push
```

## Every session (any repo)
```bash
cd ~/code/<repo>
git pull                       # 1. start from the latest version
# 2. do the work
git status                     # 3. see what changed
git add .
git commit -m "Add: <what you did>"
git push                       # 4. it now shows on your profile
```

## Daily glossary steps (10 minutes)
```bash
cd ~/code/ai-glossary && git pull
mkdir -p terms/01-foundations
cp TEMPLATE.md terms/01-foundations/machine-learning.md
# read the source for 5 minutes, then fill in the file in your own words
# add a row to the table in README.md and tick the box in ROADMAP.md
git add . && git commit -m "Add: machine learning" && git push
```
Sunday: `cp reviews/TEMPLATE-review.md reviews/week-01.md`, fill it from memory, then commit with `Review: week 01`.

## Commit message style
- `Add: <thing>` for something new
- `Update: <thing>` for a change
- `Fix: <thing>` for a bug
- `Review: week NN` for reviews

## Repo map
| Track | Repo | Commit when |
|---|---|---|
| A. Python and command line | python-practice | Every Wednesday |
| B. AWS MLA | aws-mla-notes | Every AWS session (notes + lab code) |
| C. Nestmate | nestmate (fresh repo) | Every build session |
| D. Data pipeline | sports-data-pipeline | Every Thursday |
| E. Forage HPE | hpe-rest-service | Dec 13 and Dec 20 |
| F. AI glossary | ai-glossary | Daily |

## For build projects (Nestmate, pipeline)
Work on a branch for each feature, then merge with a pull request. Reviewers notice this.
```bash
git switch -c feature/login     # new branch
# work, commit, push
git push -u origin feature/login
# open a pull request on GitHub, read your own diff, merge it
git switch main && git pull
```

## Never commit
Passwords, API keys, AWS keys or `.env` files. Add a `.gitignore` with `.env` in it **before** the first commit of any project that uses keys. If a key is ever pushed, delete it in AWS or Supabase immediately and make a new one.
