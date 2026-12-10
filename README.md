# DevOps-Git-Workflow-Assessment

# DevOps Git Workflow Assessment

## Project Overview

This repository demonstrates practical Git and GitHub version control skills through a documented DevOps project.

The project covers repository setup, basic Git commands, feature branching, local and remote synchronisation, pull requests, code review, branch protection, GitHub Issues, merge-conflict handling and version releases.

The purpose is to provide an accessible project that an instructor can review directly on GitHub, with screenshots and presentation materials serving as supporting evidence.

## Project Objectives

- Initialise and manage a Git repository.
- Demonstrate commonly used Git commands.
- Create feature branches and organise commits.
- Push changes to GitHub and pull remote updates.
- Open, review, approve and merge pull requests.
- Collaborate with another GitHub user.
- Apply branch protection rules.
- Understand and explain merge-conflict resolution.
- Track tasks using GitHub Issues.
- Create version tags and GitHub Releases.
- Present screenshots of the completed workflow.

## Basic Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialise a repository |
| `git clone` | Copy a remote repository locally |
| `git status` | Check the working tree |
| `git add .` | Stage changed files |
| `git commit -m "message"` | Save staged changes |
| `git branch` | List local branches |
| `git switch -c feature/project-setup` | Create and switch to a feature branch |
| `git push -u origin feature/project-setup` | Publish a feature branch |
| `git pull origin main` | Synchronise with the remote main branch |
| `git merge` | Merge changes between branches |
| `git log --oneline --graph --all` | View commit and branch history |

## Branching Strategy

The project uses a feature-branch workflow:

1. Keep the `main` branch stable.
2. Create a separate branch for new work.
3. Make descriptive, focused commits.
4. Push the feature branch to GitHub.
5. Open a pull request into `main`.
6. Request a collaborator's review.
7. Address feedback and obtain approval.
8. Merge the approved pull request.

## Remote Synchronisation

The workflow demonstrates how local changes reach GitHub and how remote changes are retrieved.

Example commands:

```bash
git remote -v
git push -u origin feature/project-setup
git switch main
git pull origin main
git status
```

## Pull Requests and Collaboration

Pull requests allow changes to be reviewed before merging.

Evidence should demonstrate a pull request from a feature branch to `main`, a collaborator's review, any requested corrections, approval and the final merge.

## Merge Conflict Handling

Merge conflicts occur when Git cannot automatically combine overlapping changes.

The standard resolution procedure is to identify the conflicting files with `git status`, inspect the conflict markers, edit the intended final content, stage the resolved files, test the result and complete the merge.

A documented resolution procedure is not proof that an actual merge conflict occurred.

## GitHub Issues and Branch Protection

GitHub Issues are used to document tasks and track completion.

Branch protection can require pull requests and approvals before changes are merged into `main`.

## Version Tags and Releases

Version tags identify important project milestones.

The release process involves creating a version tag, publishing a GitHub Release and describing the changes included.

## Assessment Evidence

The assessment should be supported by:

- A public repository containing source code and documentation.
- A visible history of meaningful commits.
- Feature-branch development.
- Evidence of remote push and pull operations.
- An actual reviewed and merged pull request.
- A completed GitHub Issue.
- Branch protection configuration.
- A published version release.
- Screenshots documenting the relevant GitHub pages and terminal output.

## Previous Practical Project

The original Git-Best-Practices repository contains previously completed work, including feature development, code review, merged pull requests, Issue #1 and release v1.0.0.

The new repository is intended to organise and present that work clearly. It must also establish its own Git history if assessed independently.

## Presentation Materials

The presentation package will contain:

- `Git_Best_Practices_Presentation.pptx`
- `Git_Best_Practices_Presentation.pdf`
- `screenshots/`
- Supporting assessment documentation

## Conclusion

This project documents the Git and GitHub workflow used in collaborative development, from repository setup and local commits to remote synchronisation, code review, merge approval and version releases.

Assessment evidence will be linked to real GitHub activity so an instructor can verify each completed task.
