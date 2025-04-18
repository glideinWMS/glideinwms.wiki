<!-- GlideinWMS Coding Style Guidelines -->

GlideinWMS uses mainly Python (Python 3) and Shell (Bash).
The goal of this style guide is to help produce clear, consistent, and correct code.

# Python Style Guide

We have based our Python guidelines on the [Google Python Style Guidelines](https://google.github.io/styleguide/pyguide.html)
which are themselves based on [PEP 8](https://www.python.org/dev/peps/pep-0008).
The [Black code formatter](https://github.com/psf/black) is also applied to the code to further improve consistency.

## Modifications to the Google style guidelines

### 3.9 Classes

In Python 3, classes implicitly inherit from `object`, so there is no need to do this explicitly.

## Additions to the Google style guidelines

### Getters/setters 

In classes that maintain no invariants, use public instance variables, and do not write accessor (getter/setter) methods.

### Private members/data 

In classes that maintain one or more invariants, use a single underscore to mark data as private.
While this is only a notational indication, not enforced by the Python interpreter, it makes it clear to the user
what is intended for use outside the class, and what is not.

### Imports 

Do
```
from glideinwms.factory import glideFactoryLib
```

not
```
import glideinwms.factory.glideFactoryLib as glideFactoryLib
```

and never: 
```
from glideinwms.factory.glideFactoryLib import *
```

### Loops/conditional statements 

Reinforcing [3.14](https://google.github.io/styleguide/pyguide.html#314-statements). Generally only one statement per line. Loops/conditional blocks should not be one-liners:

Do: 
```
if foo :
  baz()

for _ in range(10):
  baz()

```

rather than:
```
if foo: baz()

for _ in range(10): baz()

```

### Class names 

Following PEP8 CamelStyle class names. No underscores. If the class name should contain an acronym, capitalize only the first letter, like so:
```
class FactoryPidSupport(pidSupport.PidSupport):
```

(This is mostly for uniformity and better readability.) 

## Python Documentation

Document your code so we can easily generate API documentation using `epydoc`.
Refer to http://epydoc.sourceforge.net/epytext.html for EpyText documentation.
[Epydoc](http://epydoc.sourceforge.net/epytext.html) and [Sphinx](http://www.sphinx-doc.org/en/master/) support now multiple documentation formats (e.g. via the [napoleon extension](https://www.sphinx-doc.org/en/master/usage/extensions/napoleon.html)).
Write docstrings according to [PEP-257](https://peps.python.org/pep-0257/) in the [Google format](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings), which is more readable, reasonably compact, and still can be included in the API documentation. 
[Here](https://www.sphinx-doc.org/en/master/usage/extensions/example_google.html#example-google) an example and below a short one:
```python
def fetch_bigtable_rows(big_table, keys, other_silly_variable=None):
    """Fetches rows from a Bigtable.

    Retrieves rows pertaining to the given keys from the Table instance
    represented by big_table.  Silly things may happen if
    other_silly_variable is not None.

    Args:
        big_table (Bigtable): An open Bigtable Table instance.
        keys (list): A sequence of strings representing the key of each table row
            to fetch.
        other_silly_variable (str): Another optional variable, that has a much
            longer name than the other args, and which does nothing.

    Returns:
        dict: A dict mapping keys to the corresponding table row data
        fetched. Each row is represented as a tuple of strings. For
        example:

        {'Serak': ('Rigel VII', 'Preparer'),
         'Zim': ('Irk', 'Invader'),
         'Lrrr': ('Omicron Persei 8', 'Emperor')}

        If a key from the keys argument is missing from the dictionary,
        then that row was not found in the table.

    Raises:
        IOError: An error occurred accessing the bigtable.Table object.
    """ 
 ...
```

[Here](https://www.sphinx-doc.org/en/master/usage/extensions/example_google.html#example-google) is a longer example.
Type annotation is preferred, especially for Python 3. Anyway, types can also be added to the docstring, e.g. `arg1 (int): Description of arg1`

### Use single backtick for variable names and double for code snippets

Use interpreted text (single backquotes) for Python names and dotted paths, whether or not they are in scope at the location of the docstring (e.g. \`arg1\`, \`arg2\`, \`MyClass\`, \`B\` and \`B.something\`), optionally adding the appropriate :class:, :mod: etc. roles.
Use inline literal (double backquotes) for code snippets, e.g. \`\`res = fun(arg1)\`\`.

In Markdown, single, double, and triple backticks are the same; in reStructuredText (Sphynx), double backticks guarantee monospace (inline literal - Normally rendered as monospaced text. Spaces should be preserved, but line breaks will not be.) and single backticks are context dependent (interpreted text - The rendering and meaning of is domain- or application-dependent. It can be used for things like index entries or explicit descriptive markup, like program identifiers. By default, it is italicized.).


# Shell Coding Guide

We have based our Shell guidelines on the [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html).
The [Chromium OS Shell Style Guidelines \[go/cros-shstyle\]](https://chromium.googlesource.com/chromiumos/docs/+/HEAD/styleguide/shell.md) adds some nice tidbits.

Unit tests with [Bats](https://github.com/bats-core/bats-core) are highly recommended and are easier if everything is isolated in functions and a single conditional call of main is at the end.

## Modifications to the Google style guidelines

### 7.1 Function names

Avoid the `function` keyword, use a function name immediately followed by parentheses:
```shell
# Use
my_func() {
  …
}

# And not
function my_func() {
  …
}

# or
function my_func {
  …
}

# Part of a package
mypackage::my_func() {
  …
}
```

## Additions to the shell Google style guidelines

### Conditional main calling

[Bats](https://github.com/bats-core/bats-core) is a [TAP](https://testanything.org/)-compliant testing framework for Bash.
Bats is importing (sourcing) your shell scripts. 
To ease testing all commands should be inside functions and the following construct (suggested on https://stackoverflow.com/questions/29966449/what-is-the-bash-equivalent-to-pythons-if-name-main) ensures that `_main` is invoked only if the script is executed:
```shell
# Alt: [[ "$(caller)" != "0 "* ]] || _main "$@"
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    _main "$@"
fi
```

### Options and arguments parsing

Options and arguments passing when not trivial should happen via [getopts](https://man7.org/linux/man-pages/man1/getopts.1p.html).
[Here](https://stackoverflow.com/questions/16483119/an-example-of-how-to-use-getopts-in-bash) is an example.