Q1. A commit history is useful because it shows exactly what changed and when, with a message explaining why. 
If a bug shows up, I can look through the history to find which commit caused it instead of guessing.
For example, in my scm-lab-evidence repo, if something broke in README.md, 
I could check the commit "Add student name to README" to see exactly what was added there.

Q2. Git is the tool on my own computer that tracks changes and makes commits, even offline. 
GitHub is a website that stores Git repositories online and adds features like pull requests. 
I saw this difference because the GitHub Skills exercise happened entirely on GitHub's website, 
while my scm-lab-evidence repo started as a local-only project with git init and git commit, and only connected to GitHub later when I ran git push.

Q3. Using a branch and pull request instead of editing main directly reduces the risk of breaking the main version of the project. 
Changes can be reviewed before they're merged, so mistakes get caught early instead of going straight into the code everyone uses.

Q4. Local only (just my computer): git init, git add, git commit, git status, git diff, git log, git switch, git merge, git branch -d, git restore, git clone. 
Changed GitHub: git push (this uploads my commits). git pull downloads from GitHub but only changes my local copy.
