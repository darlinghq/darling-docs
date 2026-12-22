# Contributing

If you are familiar with how GitHub Pull Requests work, you should feel right at home contributing to Darling. 

Before you write code, read [AGENTS.md](https://github.com/darlinghq/darling/blob/master/AGENTS.md) in the main repository. Its rules are for people too, not only for AI agents. New code is based on public documentation, standards and observed behavior, never on disassembled Apple code, or on Apple source with a restrictive license, such as corecrypto. Every pull request has to say which sources the change is based on.

Most of Darling's code is in Git submodules, so your change often belongs in a different repository than `darling` itself. If you change files in several repositories, open a pull request in each one and link them to each other.

## Fork the repository

Locate the repository that you made changes in on GitHub. The following command can help. 
	
```bash
cd darling/src/external/less
git remote get-url origin
https://github.com/darlinghq/darling-less.git
```
If it is an `https` scheme then you can paste the URL directly into your browser. 

Once at the page for the repository you made changes to, click the *Fork*
button. GitHub will then take you to the page for your fork of that repository.
The last step here is to copy the URL for your fork. Use the Clone or download
button to copy it.

# Commit and push your changes

Create and check out a branch describing your changes. In this example, we will
use `reinvent-wheel`. Next, add your fork as a remote.

```bash
git switch -c reinvent-wheel
git remote add my-fork git@github.com:user/darling-less.git
```

The `git switch` step matters in submodules, because Git doesn't check out a branch in them by default.

After this, push your commits to your fork. 

```bash
git push -u my-fork reinvent-wheel
```

The `-u my-fork` part is only necessary when a branch has never been pushed to your fork before. 

# Submit a pull request

On the GitHub page of your fork, select the branch you just pushed from the
branch dropdown menu (you may need to reload). Click the *New pull request*
button. Give it a useful title and descriptive comment. After this, you can
click create.

After this, your changes will be reviewed by a Darling Project member.

Once a change to a submodule is merged, the `darling` repository still has to be updated to use the new commit. The maintainers have a workflow that does this for nearly all the submodules, so you don't need to open a pull request for it.
