# Contents

- [Python](#python)
- [Git](#git)
- [Testing](#testing)

# Python<a name="#python"></a>
This app will be written for Python 3. 

## Installing on Windows
Python doesn't come bundled with Windows and there's no package manager on Windows, so installing Python and Python packages is a pain. I recommend installing Python using the [Anaconda][anaconda] distribution, which is basically a big package that contains Python and a bunch of scientific libraries that have been tested to work with each other. Anaconda also comes with a package manager, which makes installing/uninstalling libraries way easier. Anaconda weighs in at a few GB due to the number of packages that it installs by default, so if you just want Python and the package manager you can install [Miniconda][miniconda].

## Installing on macOS, Linux
I would still recommend installing Anaconda so that your development version of Python doesn't interact with the version of Python bundled with the operating system. If you refuse to install Anaconda, you can use your package manager on Linux or [Homebrew][homebrew] on macOS to install Python 3 and any other dependencies.

## Dependencies
Dependencies are specified in `requirements.txt`. You can install them like so:
```bash
pip install -r requirements.txt
```

## Linting
One of the dependencies that the project installs is `flake8`, which is a linter and style checker. If your code has syntactic errors or doesn't conform to the Python style guide, `flake8` will yell at you. All code submitted to the repository should pass `flake8` without errors or warnings according to the [[style guide|Style Guide]]. Note that modifying the `flake8` settings is necessary, as discussed in the style guide.

I highly recommend a text editor like Sublime Text or Atom with support for a `flake8` plugin. This will allow you to lint as you write the code. If you're using Sublime Text, install Sublime Text [package management][packages], restart Sublime Text, then install the `SublimeLinter-flake8` plugin via Cmd-Shift-P or Ctrl-Shift-P.

# Git<a name="#git"></a>
`git` is popular, but kind of sucks to use from the command line. I recommend a free GUI app like [GitKraken][gitkraken], [SourceTree][sourcetree], or [GitHub Desktop][ghdesktop]. GitKraken looks nice, but it's a whopping 240MB. SourceTree doesn't have the greatest interface on Windows. GitHub Desktop feels overly simplified. They all have their quirks, so just pick one and try it out. If you've never used `git` before, you can read the Bible [here][git-book]. If you don't have an entire week to read the book, you can read a short tutorial [here][git-tutorial].

# Testing<a name="#testing"></a>
Tests will be written using `pytest`. Details will be added as things progress.


[anaconda]: https://www.continuum.io/downloads
[git-book]: https://git-scm.com/book/en/v2
[homebrew]: https://brew.sh
[git-tutorial]: https://www.liquidlight.co.uk/blog/article/git-for-beginners-an-overview-and-basic-workflow/
[virtualenv]: http://python-guide-pt-br.readthedocs.io/en/latest/dev/virtualenvs/
[miniconda]: https://conda.io/miniconda.html
[packages]: https://packagecontrol.io/installation
[gitkraken]: https://www.gitkraken.com
[sourcetree]: https://www.sourcetreeapp.com
[ghdesktop]: https://desktop.github.com