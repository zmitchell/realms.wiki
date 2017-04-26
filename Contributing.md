This project will use what's called a "triangular workflow" (you can read a little bit about triangular workflows [here][triangular]). The workflow uses three repositories (hence the name "triangular"): the main `realms` repository, your fork of `realms`, and a copy of your fork of `realms` on your computer. We'll call those repositories `upstream`, `origin`, and `local` respectively. Here's how it works:

### Getting Started
You start by forking the main `realms` repository (this will be `upstream`) using the handy "fork" button at the top of the page. If you go to your account you should have a repository called `realms` now (this will be `origin`). This is your own copy of `realms` that you can do whatever you want with. The next step is to clone your fork of `realms` onto your computer (this will be `local`). Next you'll add `upstream` as a remote repository:

```bash
$ git remote add upstream https://github.com/zmitchell/realms
```

Now your local copy of `realms` has two remotes: `upstream` and `origin`.

### Making Changes
Every time you work on code to be submitted, you will follow these steps:

1. Make changes to the code in your local repository. Make sure you write tests to cover any new functionality.
2. Check that the code passes all tests and that `flake8` returns no errors. If your code fails, you'll need to fix it before moving on.
3. Commit your code to your local repository. Remember that commits should be small, conceptual changes made to the code base. Your local repository has now recorded the changes made to your code.
4. Update your local repository with any changes made to `upstream`. 

Changes to the code in `upstream` may have been submitted while you were working on your code, so you want to make sure that the code you submit doesn't undo any fixes already submitted.

```bash
$ git fetch upstream
$ git rebase upstream/master
```

This will fetch the changes made to `upstream` and make your changes on top of *that* code rather than the version you originally had. You can read a little bit more about keeping your fork up to date [here][forks] and [here][forks-gh].

5. Check that your code passes all tests and that `flake8` returns no errors. Fix any errors or failing tests. You should have done this once before, but now your changes have been made on top of different code so we want to make sure that nothing has been broken.
6. Push your changes to `origin`. The changes you made to the code on your computer are now reflected in the code on your GitHub account.
7. Submit a pull request. You can read about how to create a pull request [here][pr].


[pr]: https://help.github.com/articles/creating-a-pull-request-from-a-fork/
[forks]: http://stackoverflow.com/a/40984149
[forks-gh]: https://help.github.com/articles/syncing-a-fork/
[triangular]: https://github.com/blog/2042-git-2-5-including-multiple-worktrees-and-triangular-workflows#improved-support-for-triangular-workflows