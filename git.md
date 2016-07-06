# Commands

## committing code

```sh
git commit -m 'Short summary of your changes`
```

## branching

Branches are pointers to a specific commit

> **branch early, and branch often**

Create a new branch:
```sh
git branch [branch_name]
```

Switched between branches:
```sh
git checkout [branch_name]
```

Create a new branch AND check it out at the same time, you can simply type:
```sh
git checkout -b [your_branch_name]
```

## merging two branches

Merging in Git creates a special commit that has two unique parents. A commit with two parents essentially means "I want to include all the work from this parent over here and this one over here, and the set of all their parents."
```sh
git merge [branch_name]
```
Don't forget to switch to right branch first!

## Rebasing branches

Rebasing essentially takes a set of commits, "copies" them, and plops them down somewhere else.
```sh
git rebase [branch_name]
```

## HEAD

HEAD is the symbolic name for the currently checked out commit -- it's essentially what commit you're working on top of.

HEAD always points to the most recent commit which is reflected in the working tree. Most git commands which make changes to the working tree will start by changing HEAD.

Normally HEAD points to a branch name (like bugFix). When you commit, the status of bugFix is altered and this change is visible through HEAD.

### Detaching HEAD

Detaching HEAD just means attaching it to a commit instead of a branch. This is what it looks like beforehand:

HEAD -> master -> C1

```sh
git checkout [commit_hash]
```

# Settings

## Configure git to use proxy

Check what settings are used right now:
```bash
git config --global --get http.proxy
```

Use the following command to change http proxy server:
```bash
git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080
```

Reset settings:
```bash
git config --global --unset http.proxy
```

# References

* [Learn Git Branching](http://learngitbranching.js.org/)