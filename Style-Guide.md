## Linting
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

## Docstrings
All functions and classes should have informative docstrings (see [here][docstrings] for an overview of the docstring syntax). Docstrings for functions and classes contain at minimum a single line description.
```python
def add_two_numbers(num1, num2):
    """
    Returns the sum of the arguments
    """
    return num1 + num2
```
If the docstring contains more than the one-line description, put a blank line between the short description and the extended description. 
```python
def somefunc(arg1, arg2, arg3):
    """
    Short description goes here
    
    Extended description starts here
    """
    ...
```
Function arguments and return types should be documented in the extended description.
```python
def add_two_numbers(num1, num2):
    """
    Returns the sum of the arguments
    
    :param num1: A number to add
    :type num1: float
    :param num2: A number to add
    :type num2: float
    :return Sum of `num1` and `num2`
    :rtype float
    """
    return num1 + num2
```
Classes should have a short description, an optional extended description, and a description of the arguments to the `__init__` method if one exists. The description of both the class and the `__init__` method should be placed between the name of the class and the declaration of the `__init__` method.
```python
class Rectangle(object):
    """
    A rectangle object

    Stores the width and height and calculates the area from them.

    :param width: Width of the rectangle
    :type width: float
    :param height: Height of the rectangle
    :type height: float
    """
    def __init__(self, width, height):
        self.width = width
        self.height = height
        self.area = width * height
        return
```

## Naming
- Function names should be snake-cased (all lowercase with multiple words separated by underscores) like so: `some_function_name()`.  
- Functions that check boolean conditions should start with "is" when possible i.e. `is_active()` is preferable to `check_if_active()`. 
- Class names should be CapCased.
- Property names should be nouns and method names should be verbs.
- The variable names `data` and `value` should be avoided as they are ambiguous as to their contents.
- Method names containing `handle` should be avoided as their effects are ambiguous.
- In general, long unambiguous names are preferred to short ambiguous names

[code-style]: http://python-guide-pt-br.readthedocs.io/en/latest/writing/style/#code-style
[docstrings]: http://romanvm.pythonanywhere.com/post/autodocumenting-your-python-code-sphinx-part-i-5/