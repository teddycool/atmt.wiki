## **Contributing a Feature (Short Version)**
This guide summarizes contributing a feature when the project uses main directly (no develop branch).  

![git-strategy](https://github.com/user-attachments/assets/695b5c0b-fbe9-41f4-b80a-79bdda1900f2)


**I. Setup (One-time):**

1. Fork the repo.  
2. Clone your fork.  
3. Add upstream: git remote add upstream \<original\_repo\_url\>

**II. Before Each Feature:**

1. Sync with upstream main:  
   Bash  
   `git fetch upstream`  
   `git checkout main`  
   `git merge upstream/main`  
   `git push origin main`

**III. Feature Development:**

1. Create feature branch: git checkout \-b feature/name main  
2. Code & commit: git add . then git commit \-m "Descriptive message" (repeat often)  
3. Test thoroughly.  
4. Push: git push origin feature/name

**IV. Pull Request (PR):**

1. Create PR on GitHub.  
2. Details:  
   * Base repo: Original repo.  
   * Base branch: main.  
   * Head repo: Your fork.  
   * Head branch: Your feature branch.  
   * Title: Concise.  
   * Description (Crucial): Detailed explanation (motivation, implementation, testing, etc.).  
   * Reviewers: Mention if known.

**V. Review & Merge:**

1. Address feedback (push changes to your branch).  
2. Maintainer merges.

**VI. Cleanup (Recommended):**

1. Update local main: git checkout main; git fetch upstream; git merge upstream/main; git push origin main  
2. Delete local branch: git branch \-d feature/name  
3. Delete remote branch: git push origin \--delete feature/name

**Key Points:** Sync often, write descriptive PRs, keep PRs small, test well, be patient. The key difference is syncing and branching from main instead of develop.