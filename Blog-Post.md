
# Unlocking Collaborative Power with Git, GitHub, CI/CD, and LLMs in Pharma

The **R Consortium Submission Working Group** recently hosted a webinar: [*[Unlocking Collaborative Power with Git, GitHub, CI/CD, and LLMs in Pharma](https://r-consortium.org/webinars/unlocking-collaborative-power-with-git-github-ci-cd-and-llms-in-pharma.html)*](https://r-consortium.org/webinars/unlocking-collaborative-power-with-git-github-ci-cd-and-llms-in-pharma.html).

This session pulled back the curtain on a unique real-world project where more than **15 programmers from across the pharmaceutical industry** came together to collaborate using modern software practices. Using the **R Consortium Submission Pilot 5** project as an example, we demonstrated how open-source tools can transform the way statisticians and programmers work.

---

## Highlights from the Session

🔹 **GitHub for Collaboration**
We showed how GitHub enabled programmers from different companies to review code changes, raise discussions directly in the code, and track progress. This transparency and auditability created shared accountability and accelerated consensus.

🔹 **CI/CD, LLM and Automation**
Using GitHub Actions, the team maintained a clean, production-ready codebase while building a **QC automation engine**. This not only saved time but also reduced manual errors. A simple automation at first (like auto-deploying a slide or webpage) can become the foundation for more complex workflows—like validating datasets with `diffdf` or even automating figure QC with AI.

🔹 **renv for Reproducibility**
A critical enabler of collaboration was renv, which ensures a consistent R environment across all contributors. By capturing package versions in a lockfile, every programmer could reproduce results reliably—even across different operating systems and company infrastructures. The lockfile also laid the foundation for further automation: in Pilot 5, we leveraged it to support a workflow where a LLM authored an ADRG (Analysis Data Reviewer’s Guide) section. 

---

## Where Do I Start?

Many questions we received centered on **“Where should I start?”**—both as individuals and organizations.

👉 **For individuals:**

* Start small! Contribute to an **open-source project** to get hands-on Git practice.
* Learn CI/CD by setting up something simple, like auto-deploying a page. Both Eric and Eli shared how they started this way before moving into more advanced workflows.

👉 **For organizations:**

* Don’t overcomplicate Git adoption. As Eli said, *“The fastest way to kill enthusiasm is to make it look super complicated.”*
* Small projects with 2–3 contributors may only need a **main branch**. Larger teams benefit from structured branching (feature branches, pull requests, issue boards).
* A designated **Git “leader”** helps track best practices, manage issues, and resolve conflicts.
* Remember: there’s **no one-size-fits-all**—tailor the workflow to your team’s needs.

---

## Industry Momentum

Are companies moving to Git? **Yes!** Several pharma organizations are already adopting Git workflows for programming, though strategies differ.



* **GSK:** GSK employs a DEV–Feature–Main branching strategy with tagging, integrated with JIRA for project management. To address the proliferation of long-lived branches, they adopted an agile framework with short-lived feature branches, encouraging completion within a three-week sprint. Over time, users became more comfortable with Git, and many initial pain points diminished through repeated experience across study teams. While they experimented with managing project work directly in GitHub, they ultimately found JIRA’s integration more effective and chose it as their primary project management tool.

* **Roche:** Roche uses Git as the version control system for clinical trial reporting and is evaluating three branching strategies. (1) Trunk-based development, where developers commit directly to a single main branch with frequent, small changes to minimize merge conflicts; (2) Feature branching with a single main branch, where main serves as the stable source of truth for code and metadata while short-lived feature branches are reviewed, stabilized, and merged back; and (3) our current practice, a more conservative devel–feature–main structure that restricts direct merges into main. Feedback from users suggests simplifying the current setup, with a slight preference toward the feature branch strategy.

* **Novo Nordisk:** Novo Nordisk uses Git-based workflows integrated with cloud infrastructure to manage clinical trial reporting programs. Individual users (e.g., User A, User B) develop locally and commit their work to personal repositories, which are synchronized with a remote repository hosted on Azure. Updates to the remote repository trigger an agent, which automatically syncs changes into the trial program folder within the SCE (Statistical Computing Environment). OneDrive provides an additional layer for local file storage, while Git push/pull ensures controlled versioning and collaboration. This setup balances local flexibility with centralized automation, ensuring reproducibility, auditability, and smooth integration into the production SCE.

* **Merck:** Merck tested out several approaches with more hierarchical branching with something like devel vs just branching off main with short-lived feature branches (i.e. github flow). They settled on the latter as it led to easier maintenance and less merge conflicts. Their advice was “don’t make main branch feel sacred, as if people are scared to merge to main then you will end up with many long-living feature branches and inevitable conflicts” - for them main branch does not equate to “QC’ed code” - QC is separate.


* **Denali:** As a small company, Denali follows a simple, streamlined Git strategy with a single main branch per study and dedicated subfolders within each repository for reporting events. In RStudio, each reporting event has its own project, and development work is organized into feature branches that can be as granular as updating a single program or broader when changes are related. Second-line QC programs are added directly into the relevant feature branches, which are then submitted as pull requests (PRs). After peer review by another team member, the feature branch is merged into main and deleted to reduce clutter. To balance workload and avoid bottlenecks, PR review responsibilities are shared across the team.


---

## Open Source as a Learning Ground

Finally, remember that open source is the best playground to **observe, experiment, and learn**. The [R Consortium](https://r-consortium.org/) itself thrives on contributions from individuals and companies who want to push the boundaries of collaboration in pharma data science.

👉 Interested in joining? Learn more at [R Consortium](https://r-consortium.org/).

---

✨ **Takeaway:** Whether you’re an individual learning Git for the first time, or an organization looking to modernize programming workflows, the journey starts small—but the potential impact is huge.
