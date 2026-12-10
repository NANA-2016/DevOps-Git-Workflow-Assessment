# DevOps-Git-Workflow-Assessment

# DevOps Git Workflow Assessment

## Project Overview

This repository demonstrates practical Git and GitHub version control skills through a documented DevOps project.

The project covers repository setup, basic Git commands, feature branching, local and remote synchronisation, pull requests, code review, branch protection, GitHub Issues, merge-conflict handling and version releases.

The purpose is to provide an accessible project that an instructor can review directly on GitHub, with screenshots and presentation materials serving as supporting evidence.

## Project Objectives

- Initialise and manage a Git repository.
- 
<img width="1915" height="902" alt="a best practice repository" src="https://github.com/user-attachments/assets/9596dd67-b9d3-406f-aad4-8b4bceea0c6d" />

<img width="751" height="205" alt="a createnew branch and switch to new branch" src="https://github.com/user-attachments/assets/ca2884a8-4c8f-4317-b144-6b187ab33bde" />

  
- Demonstrate commonly used Git commands.
- Create feature branches and organise commits.
<img width="751" height="205" alt="a createnew branch " src="https://github.com/user-attachments/assets/a179c019-e477-463a-adbf-4284616b698b" />

- 
- Push changes to GitHub and pull remote updates.
- Open, review, approve and merge pull requests.

- <img width="785" height="857" alt="a git add,commit,pull and push" src="https://github.com/user-attachments/assets/09859177-a230-4c65-9d51-3731fff75f86" />


<img width="785" height="857" alt="a git add,commit,pull and push" src="https://github.com/user-attachments/assets/2756ab51-355d-4d07-88fb-b3ace49a58d6" />

- Collaborate with another GitHub user.

- <img width="852" height="806" alt="a adding 1" src="https://github.com/user-attachments/assets/9b68b24d-79cb-4e2b-bd3c-e0cf91c8ef83" />

- Apply branch protection rules.
- 
- <img width="785" height="857" alt="a git add,commit,pull and push" src="https://github.com/user-attachments/assets/c4e926f9-9a8c-4966-8e55-c4788223788d" />

<img width="785" height="857" alt="a git add,commit,pull and push" src="https://github.com/user-attachments/assets/557b36f2-9a60-4c12-b9ef-88568130b795" />


- Understand and explain merge-conflict resolution.

- 
- Track tasks using GitHub Issues.
- Create version tags and GitHub Releases.

- 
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

<img width="1600" height="932" alt="a merge done between contributor and owner" src="https://github.com/user-attachments/assets/57b7b530-336b-48ac-9253-381555961a90" />


## GitHub Issues and Branch Protection

GitHub Issues are used to document tasks and track completion.

Branch protection can require pull requests and approvals before changes are merged into `main`.

<img width="762" height="212" alt="a new branch creation" src="https://github.com/user-attachments/assets/97e2e07f-baf7-45a3-9761-356716c78685" />


## Version Tags and Releases

Version tags identify important project milestones.

The release process involves creating a version tag, publishing a GitHub Release and describing the changes included.

<img width="1020" height="897" alt="A GIT TAGS" src="https://github.com/user-attachments/assets/95d69446-ff4b-4b8e-add2-7959eb426c0b" />

<img width="1907" height="962" alt="a project protection" src="https://github.com/user-attachments/assets/494c93c6-be7d-46a2-a234-613f5993ef3a" />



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
