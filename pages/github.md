# Git / Github

### 1. [Initialize a git repo locally](#1-initialize-a-git-repo-locally)
In the folder you want git to be initialized:
```bash
$ git init
```

### 2. [Status of a local repo:](#status-of-a-local-repo)
```bash
$ git status
```

### 3. [Committing the changes to the tree (not remotely):](#committing-changes-locally)
```bash
$ git commit -m "for inline messages"
OR
$ git commit -F message_file_path_for_complex_message
```

### 4. [Push to remote repo (github usually):](#push-to-remote-repo)
```bash
$ git push -u <remote_name> <branch_name>
```
Example:
```bash
$ git push -u origin master
```

### 5. [Configuring local git details globally:](#configuring-local-git-globally)
```bash
$ git config --global user.email "email_here"
$ git config --global user.name "github_name"
```

### 6. [Add, Modify or remove a remote:](#add-modify-remove-remote)
Inspect remotes:
```bash
$ git remote -v
```
Add:
```bash
$ git remote add <remote_name> <remote_path>
```
Modify:
```bash
$ git remote set-url <remote_name> <remote_path>
```
Remove:
```bash
$ git remote rm <remote_name>
```
Example:
```bash
$ git remote set-url origin https://github.com/<github_name>/<reponame>.git
```
The url can a be ```https``` or ```ssh``` path. <br/>
SSH is preferrabe as it doesn't require to input the password for each push. <br/>

### 7. [Adding SSH Key to github:](#adding-ssh-key-to-github)
Generating a SSH key is addressed in [Security](/pages/security.md#generating-ssh-key). <br/>
Go to ```Profile -> Settings -> SSH and CPG Keys -> New SSH Key``` and paste the contents of the generated .pub SSH Key.

#### Test connection:
```bash
$ ssh -T git@github.com
```
#### Expected output:
```cli
$ The authenticity of host 'github.com (140.82.121.3)' can't be established.
ED25519 key fingerprint is: SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
This key is not known by any other names.
```
When asked answer ```yes``` and all should be good.
Now you can push directly via SSH.

> **_NOTE_**: Your remote url needs to be the SSH one for this to work, **not** the HTTPS one.

### 8. [Merge vs Rebase](#merge-vs-rebase)
Merge will just create a new commit on top of the destination branch and will contain the changes from the commits of the source branch. <br/>
The destination branch knows about the source branch and where the merge occured. <br/>
Merging doesn't keep the history linear.

```bash
$ git merge <branch-source> <branch-destination>
```
```cli
(1) A -> B -> C -> F1
                   ^
                   | merge
                   |
(2)      D -> E -> F

Suppose (1) is main branch and (2) a feature branch.
Merging (2) into (1) will create a new commit on top of (1) aka (F1) that contains all the changes of
that feature branch.
```

Rebase will try to replay all the commits from the source branch on top of the destination branch and new commit hashes will be generated for all commits. <br/>
The destination branch doesn't know anymore about the source branch, nothing to link it back to it. <br/>
Rebasing keeps the history linear.
```cli
$ git rebase <branch-source> <branch-destination>
```
```cli
(1) A -> B -> C
(2)      D -> E -> F
(1+2) A -> B -> C -> D1 -> E1 -> F1

Suppose (1) is main branch and (2) a feature branch.
Rebasing (2) into (1) will replay the changes on top of (1) and create a new commit hashes (D1, E1, F1)
for each commit in (2) resulting in (1+2).
```
<details>
<summary> Expand for a nicer visualization </summary>
<img width="1270" height="720" alt="merge_rebase" src="../assets/merge_rebase.png" />
</details>

### 9. [Fetch changes](#fetch-changes)
Pull down changes into currently active branch from a remote branch but **do not apply** them. <br/>
HEAD pointer doesn't move. <br/>
To later apply the changes, ```git rebase``` or ```git merge``` shall be used.
```bash
$ git fetch <remote-name>
```

### 10. [Pull changes](#pull-changes)
Pull down changes into currently active branch from a remote branch and try to apply them. <br/>
A strategy for doing so will be required. Either ```merge``` or ```rebase```. </br>
Refer to [Merge vs Rebase](#merge-vs-rebase) for what strategy is best for you.
```bash
$ git pull <remote-name> --rebase
OR
$ git pull <remote-name> --merge
```

### 11. [Creating and deleting braches](#creating-and-deleting-branches)
```bash
$ git branch <new-branch-name>
```
Switch to branch:
```bash
$ git checkout <new-branch-name>
```
Shorthand for both:
```bash
$ git checkout -b <new-branch-name>
```
Delete branch locally and/or remotely:
```bash
$ git branch -d <branch-name>
AND/OR
$ git push -d <remote-name> <branch-name>
```

### 12. [Stashing changes](#stashing-changes)
See a list of current stashes and the modified files:
```bash
$ git stash list
$ git stash show
```
Stash away uncommited changes for later reuse. Think of it like a ```push``` on a stack with it's corresponding ```pop```.
```bash
$ git stash
```
To apply the stash at index N:
```bash
$ git stash apply N
OR
$ git stash apply stash@{N}
```
To delete a stash (last) or all of them:
```bash
$ git stash drop
OR
$ git stash clear
```

### 13. [Change default terminal editor](#change-default-terminal-editor)
Change the default VIM text editor to some new one, like ```nano``` or ```nvim```.
```bash
$ git config --global code-editor "<new-editor-command>" 
```

## References Used
- https://stackoverflow.com/questions/74037903/how-to-upload-a-local-repository-to-github
- https://stackoverflow.com/questions/42830557/git-remote-add-origin-vs-remote-set-url-origin
- https://stackoverflow.com/questions/75272888/adding-an-ssh-key-to-github-from-git
- https://github.com/orgs/community/discussions/23171
- https://stackoverflow.com/questions/8588768/how-do-i-avoid-the-specification-of-the-username-and-password-at-every-git-push
- https://stackoverflow.com/questions/1709177/pull-a-certain-branch-from-the-remote-server
- https://stackoverflow.com/questions/69723530/pulling-latest-repo-changes-to-your-branch
- https://medium.com/@eloquentcoder/the-complete-guide-to-git-pull-from-your-first-fetch-and-merge-to-mastering-rebase-strategies-and-c4f54890fe2a