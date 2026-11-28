# M000 — GitHub Foundation

## Objective

Establish a secure and intentional foundation for using Git and GitHub as part of my engineering learning journey.

The goal of this milestone was not simply to create a repository, but to understand the basic workflow behind local version control, remote repositories, authentication, and responsible public documentation.

## Starting Point

At the beginning of this milestone:

- Git was not available in my local environment.
- My GitHub profile had limited technical activity.
- I had not yet established a structured workflow between Git and GitHub.
- There was no defined publication policy for academic, personal, and project materials.

## What I Did

During this milestone, I:

- reviewed and updated my GitHub professional identity;
- enabled two-factor authentication (2FA);
- established guidelines for public, sanitized, private, and non-versioned content;
- installed and configured Git locally;
- diagnosed and resolved a terminal PATH issue;
- configured commit authorship using GitHub's private `noreply` email;
- created and initialized a local Git repository;
- practiced the Working Directory → Staging Area → Commit workflow;
- created the first intentional commit;
- created a remote GitHub repository;
- connected the local repository to the remote using `origin`;
- authenticated Git operations through Git Credential Manager;
- performed the first `push`;
- configured and validated upstream tracking between `main` and `origin/main`;
- practiced change inspection and selective staging.

## Core Concepts Learned

### Git and GitHub

Git is the version control system used to track changes and maintain project history.

GitHub is a platform that hosts Git repositories and adds collaboration and project-management capabilities.

They are related, but they are not the same thing.

### Basic Git Workflow

```text
Working Directory
       ↓
    git add
       ↓
Staging Area
       ↓
   git commit
       ↓
Local Repository
       ↓
    git push
       ↓
Remote Repository
```

### Authorship and Authentication

Commit authorship and GitHub authentication serve different purposes:

- `user.name` and `user.email` identify the author recorded in a commit.
- Authentication establishes permission to interact with a remote repository.

### Local and Remote Branches

The local `main` branch is configured to track `origin/main`, allowing Git to compare the local branch with its remote-tracking reference.

### Change Inspection and Selective Staging

Inspecting changes before committing helps maintain a clear and intentional project history.

The following commands support this workflow:

| Command | Purpose |
| --- | --- |
| `git status` | Inspect the current repository state. |
| `git diff` | Inspect unstaged changes to tracked files. |
| `git diff --cached` | Inspect changes prepared for the next commit. |
| `git add <file>` | Select specific content for staging. |
| `git log --oneline` | Inspect the summarized commit history. |
| `git --no-pager` | Run a Git command without opening the pager. |

## Troubleshooting Lessons

During the environment setup and documentation process, I encountered two practical issues:

- Git was installed but initially unavailable through the terminal PATH.
- An accidental file was generated while interacting with the Git output pager.

Both situations reinforced the importance of inspecting the environment, identifying the cause, applying a targeted correction, and validating the resulting state before proceeding.

## Security and Publication Principles

This journey follows a responsible publication policy:

- No passwords, tokens, private keys, recovery codes, or environment secrets are committed.
- Sensitive project information remains private.
- Academic work is curated with academic integrity in mind.
- Public repositories prioritize learning evidence over exposing complete restricted solutions.
- Professional or organizational confidential information is never published without authorization.

## Evidence

The following results have been validated:

- Git installed and operational.
- Commit identity configured with email privacy protection.
- Local repository initialized.
- First commit created: `95c0b6b`.
- Remote `origin` configured.
- GitHub authentication completed.
- First commit successfully pushed to GitHub.
- Upstream tracking configured.
- Initial publication validated locally and on GitHub.
- Selective staging practiced.

## Key Takeaway

The most important lesson from this milestone is that using GitHub professionally starts before publishing code.

It starts with understanding version control, creating intentional history, protecting sensitive information, investigating unexpected behavior, and knowing what should — and should not — become public.

---

**Status:** In progress — final documentation and roadmap validation pending.