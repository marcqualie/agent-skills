---
name: create-pr
description: Create a Pull Request using gh CLI
license: MIT
disable-model-invocation: true
allowed-tools: Bash(gh pr create *) Bash(gh pr view *) Bash(git add *) Bash(git commit *) Bash(git push *)
---
Do not include details about the local system or tools in the commits or PR descriptions.
Git commit a summary of work on this branch if not already committed.
Commit messages and PR descriptions are designed for human consumption, so keep them brief and accurate.
Create a Draft GitHub Pull Request assigned to @me using `gh pr create --draft --assignee @me`.
Set the description as a summary of the changes on this branch.
Show the link to the PR after creation.
Open the PR in the browser using `gh pr view {id} -w`.
