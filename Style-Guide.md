Code should follow Python idioms as described [here][code-style]. Submitted code should also conform to the PEP8 style guide with minor exceptions discussed below. The easiest way to conform to PEP8 is to install and use a linter such as `flake8` (see [[Development Environment|Development Environment]] for instructions). 

In Sublime Text it is possible to ignore specific errors or change linter settings, so minor modifications have been made. Warning `W391` (blank line at the end of the file) may be ignored, as UNIX convention is to end files with a newline character. Maximum line width may also be increased from 79 characters to 99 because it's 2017 and no one is using an 80 character wide terminal any more. You can implement these changes by navigating to the SublimeLinter settings via `Tools>SublimeLinter>Open User Settings` and making the following changes:

```text
{
    "user": {
        ...
        "linters": {
            "flake8": {
                "@disable": false,
                "args": [],
                "builtins": "",
                "excludes": [],
                "executable": "",
                "ignore": "", // set this to "W391"
                "jobs": "1",
                "max-complexity": -1,
                "max-line-length": 79, // set this to 99
                "select": "",
                "show-code": true
            }
        },
        ...
    }
}
```
[code-style]: http://python-guide-pt-br.readthedocs.io/en/latest/writing/style/#code-style