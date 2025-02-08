## **Contributing a Feature (Short Version)**

This guide summarizes contributing a feature to atmt-project that uses a develop branch.  
**I. Setup (One-time):**

1. Fork the repo.  
2. Clone your fork.  
3. Add upstream: git remote add upstream \<original\_repo\_url\>

**II. Before Each Feature:**

1. Sync with upstream develop:  
   Bash  
   `git fetch upstream`  
   `git checkout develop`  
   `git merge upstream/develop`  
   `git push origin develop`

**III. Feature Development:**

1. Create feature branch: git checkout \-b feature/name develop  
2. Code & commit: git add . then git commit \-m "Descriptive message" (repeat often)  
3. Test thoroughly.  
4. Push: git push origin feature/name

**IV. Pull Request (PR):**

1. Create PR on GitHub.  
2. Details:  
   * Base repo: Original repo.  
   * Base branch: develop.  
   * Head repo: Your fork.  
   * Head branch: Your feature branch.  
   * Title: Concise.  
   * Description (Crucial): Detailed explanation (motivation, implementation, testing, etc.).  
   * Reviewers: Mention if known.

**V. Review & Merge:**

1. Address feedback (push changes to your branch).  
2. Maintainer merges.

**VI. Cleanup (Recommended):**

1. Update local develop: git checkout develop; git fetch upstream; git merge upstream/develop; git push origin develop  
2. Delete local branch: git branch \-d feature/name  
3. Delete remote branch: git push origin \--delete feature/name

**Key Points:** Sync often, write descriptive PRs, keep PRs small, test well, be patient.