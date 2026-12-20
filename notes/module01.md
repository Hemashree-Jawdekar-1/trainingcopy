# GitHub Overview: Student Notes (Module 01)

These notes cover the theory from Module 01. Use them to revise after the session or to look something up during the labs. Nothing here needs a computer to read, but every section ends with a small "try it" or "remember" box that links the idea to something you can do.

**What this module covers**

1. What GitHub is and how the platform is organised
2. Repositories, branches, commits, pull requests and issues
3. Collaboration: code review and Projects
4. Platform capabilities at a glance: GitHub Actions, GitHub Packages, GitHub Advanced Security and GitHub Copilot
5. Access, permissions and repository settings, including branch protection

**Contents**

- [1. What GitHub is](#1-what-github-is)
- [2. How the platform is organised](#2-how-the-platform-is-organised)
- [3. Repositories, branches, commits, pull requests and issues](#3-repositories-branches-commits-pull-requests-and-issues)
- [4. Collaboration: code review and Projects](#4-collaboration-code-review-and-projects)
- [5. Platform capabilities at a glance](#5-platform-capabilities-at-a-glance)
- [6. Access, permissions and repository settings](#6-access-permissions-and-repository-settings)
- [7. Reference: glossary, Git commands, self-check](#7-reference-glossary-git-commands-self-check)

---

## 1. What GitHub is

### Git and GitHub are different things

**Git** is a free, open-source *version control system*. It runs on your own computer and records every change you make to a set of files, so you can go back in time, compare versions and work on separate lines of work at once. Git was created by Linus Torvalds in 2005.

**GitHub** is a cloud platform built around Git. It stores Git repositories online and adds everything a team needs around the code: a web interface, pull requests, issues, project planning, automation, package hosting, security scanning, an AI coding assistant and administration for whole companies.

| | Git | GitHub |
| --- | --- | --- |
| What it is | A tool for tracking changes | A platform that hosts Git repositories and adds team features |
| Where it runs | On your computer | In the cloud (or on your own servers with GitHub Enterprise Server) |
| Needs the internet | No | Yes |
| You use it to | Commit, branch, merge, see history | Share, review, plan, automate, secure and govern |

### Why teams use it

- **One place for the work.** Code, discussion, review, planning and automation live together and link to each other.
- **A record of every change.** Who changed what, when and why is kept in the history. This matters a great deal for regulated industries such as banking and insurance.
- **Safe parallel work.** Many people can change the same project at the same time, each on their own branch, and combine the work later.
- **Automation.** Tests, builds and deployments can run automatically when something changes.

> **Remember:** Git is the engine on your computer. GitHub is the shared workshop around it.

---

## 2. How the platform is organised

### Accounts

Everything on GitHub belongs to an **account**. There are three kinds.

| Account type | Who it is for | What it holds |
| --- | --- | --- |
| **Personal account** | One person | Repositories you own, your profile, your settings. You sign in with it. |
| **Organization** | A group of people, such as a team or company | Repositories owned by the group, **teams**, members with roles, shared settings and policies. |
| **Enterprise account** | A large company with many organizations | A layer above organizations that sets company-wide policies, billing and audit for all of them. |

You always sign in with a personal account. An organization is something you are a **member** of, and an enterprise is something your organizations belong to.

```mermaid
flowchart TD
    A[GitHub accounts] --> P[Personal account]
    A --> O[Organization]
    A --> E[Enterprise account]
    P --> P1[Free]
    P --> P2[Pro]
    O --> O1[Free]
    O --> O2[Team]
    O --> O3[Enterprise Cloud]
    E --> E1[Enterprise Cloud]
    E --> E2[Groups many organizations]
```

### Plans

A **plan** decides which features an account gets and how much it can use.

| Plan | Typical use |
| --- | --- |
| **GitHub Free** | Individuals and small teams. Unlimited public and private repositories with core features. |
| **GitHub Pro** | Individual developers who want extra features on a personal account. |
| **GitHub Team** | Organizations that need more collaboration and protection features, such as more control over who can change what. |
| **GitHub Enterprise** | Large organizations. Adds identity and access management, such as single sign-on, plus compliance and audit features and central policy control. Available as **Enterprise Cloud** (hosted by GitHub) or **Enterprise Server** (hosted by your company). |

Exact limits and prices change over time, so always check the current plan comparison on GitHub's pricing and documentation pages before you plan a rollout.

### How things sit inside each other

```mermaid
flowchart TD
    ENT[Enterprise account] --> ORG1[Organization A]
    ENT --> ORG2[Organization B]
    ORG1 --> TEAM[Teams]
    ORG1 --> REPO[Repositories]
    ORG1 --> PROJ[Projects]
    REPO --> BR[Branches and commits]
    REPO --> PR[Pull requests]
    REPO --> ISS[Issues]
    REPO --> ACT[Actions workflows]
    REPO --> PKG[Packages]
    REPO --> SEC[Security features]
```

- A **repository** (repo) is the basic unit. It holds files, their full history, and the issues and pull requests about them.
- An **organization** owns many repositories and groups people into **teams** (for example *Payments Backend* or *QA*).
- Repository **visibility** is one of three values:
  - **Public**: anyone on the internet can read it.
  - **Private**: only people you give access to can see it.
  - **Internal**: visible to every member of the enterprise, but not to the public. Available on enterprise plans.

> **Try it:** Open your profile, then open the organization you were invited to. Find the list of repositories and the list of teams. Notice that the repositories belong to the organization, not to you.

---

## 3. Repositories, branches, commits, pull requests and issues

### Repository

A repository holds the files of one project and the entire history of changes to them. It also holds a `README.md` (the front page), a license, and the project's issues, pull requests, workflows and settings.

You can **clone** a repository to get a full copy on your computer, **push** your changes back, and **pull** changes that others made.

A **fork** is your own copy of someone else's repository on GitHub. Forks are used when you cannot write to the original: you change your copy, then offer the change back with a pull request.

### Commit

A **commit** is a saved snapshot of your files plus a message that says why you made the change. Each commit has a unique ID, called a hash or SHA, such as `3d3c42e`.

A good commit is small, does one thing, and has a message that explains the reason.

| Weak message | Better message |
| --- | --- |
| `changes` | `Validate account number length before saving` |
| `fix` | `Fix rounding error in interest calculation` |

### Branch

A **branch** is a separate line of work. Making a branch does not copy your files. It is just a movable label pointing at a commit, which is why branching in Git is fast and cheap.

- The **default branch** is the main line, normally called `main` (older repositories may use `master`). It should always be in a working state.
- Do new work on a **feature branch**, for example `feature/login-page` or `fix/rounding-error`.
- When the work is reviewed and ready, you **merge** the feature branch into the default branch.

### Pull request

A **pull request** (PR) is a request to merge one branch into another. It is where the team discusses and reviews the change before it becomes part of the main code.

A pull request shows:

- the **conversation**, with comments and the description;
- the **commits** included;
- the **files changed**, line by line;
- the **checks**, which are automated tests and scans that ran on the change;
- the **reviews** and who has approved.

A **draft pull request** signals that the work is not ready for review yet.

When a pull request is approved, it can be merged in one of three ways.

| Merge method | What happens | Use it when |
| --- | --- | --- |
| **Create a merge commit** | Keeps all commits and adds one merge commit | You want the full history of the branch |
| **Squash and merge** | Combines all commits into one | The branch has many small, noisy commits |
| **Rebase and merge** | Replays the commits on top of the target branch with no merge commit | You want a straight, linear history |

### Issue

An **issue** records a task, bug, question or idea. Issues are how work is tracked.

- Give an issue a **title** and **description**, then add **labels** (such as `bug` or `enhancement`), **assignees**, a **milestone** and a **project**.
- **Issue templates** make people include the right details (steps to reproduce, expected result).
- Link a pull request to an issue by writing a keyword in the pull request description, for example `Closes #42`, `Fixes #42` or `Resolves #42`. When the pull request is merged into the default branch, issue 42 closes by itself.
- Mention people with `@username` and other issues with `#number`. GitHub turns both into links.

### The everyday flow

```mermaid
flowchart LR
    I[Issue] --> B[Create branch] --> C[Commit changes] --> PU[Push] --> PR[Open pull request] --> CK[Checks run] --> RV[Code review] --> M[Merge] --> D[Delete branch]
    RV -- changes requested --> C
```

1. Pick up an issue.
2. Create a branch from the default branch.
3. Make small commits.
4. Push the branch to GitHub.
5. Open a pull request that mentions the issue.
6. Automated checks run. Reviewers comment.
7. Fix anything raised, push again, and the pull request updates itself.
8. Merge. The issue closes. Delete the branch.

> **Try it:** In a practice repository, create an issue, create a branch for it, change one line in `README.md`, open a pull request that says `Closes #1`, merge it, and watch the issue close.

---

## 4. Collaboration: code review and Projects

### Code review

Code review means a second person reads your change before it joins the main code. It finds mistakes, spreads knowledge and keeps standards consistent. In regulated work it is also the **four-eyes principle**: no single person can change production code alone.

**How a review works on GitHub**

- In the **Files changed** tab, hover a line and click the **+** to leave a comment on exactly that line.
- A reviewer can add a **suggested change**. The author sees the proposed text and applies it with one click.
- At the end the reviewer submits one of three outcomes:
  - **Comment**: feedback without a decision.
  - **Approve**: the change is good.
  - **Request changes**: the change must not be merged until fixed.
- **Conversations** can be marked resolved once addressed.

**Helpers that make review reliable**

| Feature | What it does |
| --- | --- |
| **CODEOWNERS** | A file that names the people or teams who must review changes to certain paths. For example, the security team owns `/auth/`. |
| **Required reviews** | A branch rule that blocks merging until a set number of approvals exist. |
| **Required status checks** | A branch rule that blocks merging until named automated checks pass. |
| **Draft pull requests** | Stops reviewers being asked too early. |

**Good review habits**

- Keep pull requests small. A review of 100 lines is thorough. A review of 2,000 lines is skimmed.
- Explain *why* in the description, not only *what*.
- Comment on the code, not the person. Ask questions instead of giving orders.
- Review within a day so work does not stall.

### GitHub Projects

**Projects** is GitHub's planning tool. A project is a live, spreadsheet-like view of issues and pull requests, which can come from many repositories.

- **Items** are issues, pull requests or lightweight draft items.
- **Fields** hold extra information: status, priority, sprint, estimate, owner, dates. You can add your own.
- **Views** show the same items in different ways:
  - **Table**: a sortable, filterable grid.
  - **Board**: columns such as *To do*, *In progress* and *Done*, like a Kanban board.
  - **Roadmap**: items on a timeline.
- **Automation**: built-in workflows can, for example, set an item to *Done* when its pull request is merged or its issue is closed.
- **Insights**: charts of progress over time.

Because project items are the real issues and pull requests, the board updates itself as the work moves. There is no second tool to keep in sync.

Two related features are worth knowing: **Discussions** is a forum-style space for questions and ideas that are not tasks, and **Wikis** hold longer project documentation.

> **Try it:** Create a project with a board view. Add three issues, drag one to *In progress*, then close it and see what the board does.

---

## 5. Platform capabilities at a glance

This section is a map. Later modules go deep on GitHub Actions and cover GitHub Copilot in Module 02.

### GitHub Actions: automation

**Actions** runs automated **workflows** inside GitHub, written as YAML files in the `.github/workflows` folder of a repository. An **event** (such as a push or a pull request) starts a workflow. The workflow runs **jobs** on **runners** (virtual machines), and each job is a list of **steps**.

Typical uses: build and test on every pull request, deploy to an environment, scan for vulnerabilities, label issues, publish a package on release. Workflows can use ready-made **actions** shared in the GitHub Marketplace. Runners can be hosted by GitHub or by you. Included usage depends on your plan, and public repositories can use standard GitHub-hosted runners at no charge.

*Modules 03 to 08 are about Actions.*

### GitHub Packages: store what you build

**Packages** is a package registry hosted next to your code. Teams publish and consume packages with the same permissions as the repository.

- Supports common formats including **npm**, **Maven**, **Gradle**, **NuGet** and **RubyGems**.
- Container images live in the **GitHub Container Registry** (`ghcr.io`).
- A workflow can publish a package automatically when code is merged or a release is created, and other workflows can consume it.

### GitHub Advanced Security: find and fix vulnerabilities

GitHub offers security features across the lifecycle. Some are free for everyone, and some are paid add-ons for private repositories.

| Feature | What it does |
| --- | --- |
| **Dependency graph and Dependabot alerts** | List what your project depends on and warn when a dependency has a known vulnerability. |
| **Dependabot updates** | Automatically opens pull requests to update vulnerable or outdated dependencies, including actions used in workflows. |
| **Secret scanning and push protection** | Finds passwords, tokens and keys committed by mistake. Push protection blocks the push before the secret reaches the repository. |
| **Code scanning (CodeQL)** | Analyses your source code for security flaws and shows them on pull requests. |
| **Dependency review** | Shows, on a pull request, which dependencies the change adds and whether any are vulnerable. |
| **Security advisories** | A place to privately discuss, fix and publish a vulnerability in your own project. |

Since 1 April 2025, **GitHub Advanced Security** is sold as two separate products: **GitHub Secret Protection** (secret scanning and push protection) and **GitHub Code Security** (code scanning, dependency features and security overview). Both are available to GitHub Team and GitHub Enterprise Cloud accounts. Several features, such as code scanning and secret scanning, are available for public repositories without a purchase. Licence terms change, so confirm the current rules before you commit to a design for private repositories.

### GitHub Copilot: AI assistant

**Copilot** is GitHub's AI coding assistant. It works inside editors such as VS Code, on github.com and in the command line.

- **Code suggestions** appear as you type.
- **Copilot Chat** answers questions about code, explains it, writes tests and suggests fixes.
- **Agent mode and the coding agent** can carry out multi-step tasks, such as working on an issue and opening a pull request for review.
- **Copilot code review** can add review comments on a pull request.
- **Custom instructions** let a repository tell Copilot about its standards and conventions.

Plans range from individual plans (Free and paid) to organization plans (**Copilot Business** and **Copilot Enterprise**) that add central management and policy control. Plan names, limits and availability change often, so check the current plan page.

**Copilot is an assistant, not an authority.** Always read what it produces, test it, and review it like any other contribution. You remain responsible for the code you commit.

### Where each capability sits

| Need | GitHub feature |
| --- | --- |
| Store and version code | Repositories |
| Discuss and approve changes | Pull requests, code review |
| Track and plan work | Issues, Projects |
| Build, test, deploy automatically | Actions |
| Store build output | Packages |
| Find vulnerabilities and leaked secrets | Advanced Security features |
| Write and understand code faster | Copilot |

---

## 6. Access, permissions and repository settings

### Who you are: authentication

- Sign in to GitHub with your personal account. **Two-factor authentication** (2FA) protects it, and GitHub requires it for people who contribute code on github.com.
- To work with repositories from your computer you authenticate Git with either **SSH keys** or **personal access tokens** over HTTPS. Prefer **fine-grained** tokens limited to specific repositories and permissions.
- Enterprise accounts can require **single sign-on** (SAML) so that company identities control access.
- Never put passwords or tokens in code or in a commit. Secret scanning exists because it happens often.

### What you can do: roles

**Organization roles** control the organization itself. The common ones are **Owner** (full control) and **Member** (default). There are also specialised roles, such as **Billing manager** and **Security manager**.

**Repository roles** control what a person can do in one repository. From least to most access:

| Role | Typical person | Can do (in short) |
| --- | --- | --- |
| **Read** | Reviewer, stakeholder | View and clone, comment on issues and pull requests |
| **Triage** | Project coordinator | Manage issues and pull requests, without changing code |
| **Write** | Developer | Push to branches, create branches, merge pull requests (subject to rules) |
| **Maintain** | Project manager | Manage the repository without access to sensitive or destructive actions |
| **Admin** | Repository owner | Full control, including settings, branch rules, access and deleting the repository |

Organizations on GitHub Enterprise Cloud can also create **custom repository roles**.

**Ways to give access, from best to worst practice**

1. **Teams.** Put people in teams, and give each team a role on each repository. Changing a person's access then means changing their team.
2. **Base permission.** An organization setting for the minimum access every member has on every repository. Keep it low.
3. **Individual collaborators.** Access for one person. Use sparingly.
4. **Outside collaborators.** People who are not organization members but have access to specific repositories, for example a contractor. Review the list regularly.

**Principle of least privilege:** give each person and each automation only the access needed for their job, and remove it when the need ends.

### Repository settings: a tour

Open a repository and click **Settings**. You need the Admin role to see most of it.

| Area | What you will find |
| --- | --- |
| **General** | Name, default branch, features to switch on or off (Issues, Projects, Discussions, Wikis), allowed merge methods, and the danger zone: change visibility, transfer, archive, delete. |
| **Collaborators and teams** | Who has access and with which role. |
| **Branches and Rules** | Branch protection rules and rulesets. |
| **Actions** | Which actions and workflows may run, default workflow permissions, runners. |
| **Secrets and variables** | Stored values for workflows, at repository and environment level. |
| **Environments** | Named deployment targets with approvals and secrets. |
| **Code security** | Switches for Dependabot, code scanning and secret scanning. |
| **Webhooks** | Notify other systems when events happen. |

### Protecting important branches

A **protected branch** has rules that stop risky changes to branches such as `main`. Without protection, anyone with Write access could push straight to it, or delete it.

Common rules:

| Rule | What it enforces |
| --- | --- |
| **Require a pull request before merging** | No direct pushes. Every change goes through a pull request. |
| **Require approvals** | A set number of people must approve. |
| **Dismiss stale approvals** | New commits after an approval cancel it, so reviewers see the final code. |
| **Require review from code owners** | The people named in CODEOWNERS must approve changes to their paths. |
| **Require status checks to pass** | Named automated checks, such as tests, must succeed. |
| **Require conversation resolution** | All review comments must be resolved. |
| **Require signed commits** | Commits must be cryptographically signed, which proves who made them. |
| **Require linear history** | No merge commits. Keeps history straight. |
| **Block force pushes** | Nobody can rewrite shared history. |
| **Restrict deletions** | The branch cannot be deleted. |

**Branch protection rules** are the original way to set these. **Rulesets** are the newer, more flexible way. Several rulesets can apply at once and the strictest wins. They can target branches, tags or patterns, can be managed centrally for many repositories in an organization, show who is allowed to bypass them, and can be tried in an *evaluate* mode (on supported plans) before being enforced. For new work, prefer rulesets where your plan supports them.

> **Why this matters in regulated industries:** protected branches with required reviews and required checks give you a built-in control that auditors recognise. Every change has a recorded author, a reviewer, test evidence and a timestamp. The organization **audit log** records who changed settings and permissions.

> **Try it:** In a practice repository, open **Settings → Rules** (or **Branches**), create a rule for the default branch that requires a pull request and one approval, then try to push straight to that branch from your computer and read the error.

---

## 7. Reference: glossary, Git commands, self-check

### Glossary

| Term | Meaning |
| --- | --- |
| **Repository (repo)** | A project's files, history, issues and pull requests |
| **Clone** | Copy a repository from GitHub to your computer |
| **Fork** | Your own copy of someone else's repository on GitHub |
| **Commit** | A saved snapshot of changes with a message |
| **Branch** | A separate line of work |
| **Merge** | Combine one branch into another |
| **Pull request (PR)** | A request to merge a branch, with discussion and review |
| **Issue** | A tracked task, bug or idea |
| **Review** | A teammate's feedback and decision on a pull request |
| **Protected branch** | A branch with rules that restrict how it can change |
| **Ruleset** | A flexible set of rules for branches, tags or whole organizations |
| **Organization** | A shared account that owns repositories and has members and teams |
| **Team** | A group of organization members that can be given access together |
| **Enterprise account** | A top-level account that governs many organizations |
| **Workflow** | An automated process defined in a YAML file in `.github/workflows` |
| **Runner** | The machine that runs a workflow job |
| **Package registry** | Storage for built packages and container images |
| **CODEOWNERS** | A file that names the required reviewers for parts of the code |
| **2FA** | Two-factor authentication: a second proof of identity when signing in |

### Everyday Git commands

```bash
git clone <url>                 # copy a repository to your computer
git status                      # what has changed?
git switch -c feature/my-work   # create and move to a new branch
git add <file>                  # stage a change
git commit -m "Explain why"     # save a snapshot with a message
git push -u origin feature/my-work   # send the branch to GitHub
git pull                        # fetch and merge changes from GitHub
git switch main                 # go back to the default branch
git log --oneline               # short history
```

### Self-check

Answer these without looking, then check below.

1. What is the difference between Git and GitHub?
2. Name the three kinds of GitHub account.
3. Who is the person you sign in as, and how does an organization relate to that person?
4. Why do you work on a branch instead of the default branch?
5. What does a pull request give you that a plain merge does not?
6. Which word in a pull request description closes an issue automatically, and when does it close?
7. What are the three outcomes of a review?
8. Which two products make up GitHub Advanced Security today?
9. Which repository role is the lowest one that can push code? Which is the lowest that can change repository settings and branch rules?
10. Give two rules you would put on a protected `main` branch and say why.

**Answers**

1. Git is the version control tool on your computer. GitHub is the online platform that hosts Git repositories and adds collaboration, automation and security features.
2. Personal account, organization, enterprise account.
3. You sign in as a personal account. An organization is a shared account that you are a member of. It owns repositories and groups people into teams.
4. The default branch must stay working. A branch lets you change things safely and have the change reviewed before it is merged.
5. A place for discussion, line-by-line review, automated checks and recorded approval before the change joins the main code.
6. A keyword such as `Closes`, `Fixes` or `Resolves` followed by the issue number. The issue closes when the pull request is merged into the default branch.
7. Comment, Approve, Request changes.
8. GitHub Secret Protection and GitHub Code Security.
9. Write can push. Admin can change settings and branch rules (Maintain manages the repository without the most sensitive actions).
10. For example: *require a pull request with at least one approval* so no change is merged unreviewed, and *require status checks to pass* so broken code cannot be merged.

### Key takeaways

- GitHub is a platform built around Git. Git is the engine, GitHub is the workshop.
- Accounts are personal, organization or enterprise. Plans decide the features.
- Work happens on branches. Pull requests are where changes are reviewed, checked and approved.
- Issues track the work. Projects show it as tables, boards and roadmaps.
- Actions automates, Packages stores output, Advanced Security finds problems, Copilot assists.
- Give least privilege through teams and roles, and protect important branches with rules.

### Where to read more

- GitHub Docs home: <https://docs.github.com>
- Get started: <https://docs.github.com/en/get-started>
- Repositories: <https://docs.github.com/en/repositories>
- Pull requests: <https://docs.github.com/en/pull-requests>
- Issues and Projects: <https://docs.github.com/en/issues>
- Organizations and roles: <https://docs.github.com/en/organizations>
- Actions: <https://docs.github.com/en/actions>
- Packages: <https://docs.github.com/en/packages>
- Code security: <https://docs.github.com/en/code-security>
- Copilot: <https://docs.github.com/en/copilot>
- Free interactive courses: <https://skills.github.com>
