# Code Layout

***

## Indentation
* Use 4 spaces per indentation level.
* Continuation lines should align wrapped elements.
### Reference: [PEP-8 Indentation](https://www.python.org/dev/peps/pep-0008/?#indentation)
## Tabs or spaces
* Spaces are the preferred indentation method.
* Tabs should be used solely to remain consistent with code that is already indented with tabs.
### Reference: [PEP-8 Tabs or Spaces?](https://www.python.org/dev/peps/pep-0008/?#tabs-or-spaces)
## Maximum Line Length
* Limit all lines to a maximum of 79 characters.
* For flowing long blocks of text with fewer structural restrictions (docstrings or comments), the line length should be limited to 72 characters.
### Reference: [PEP-8 Maximum Line Length](https://www.python.org/dev/peps/pep-0008/?#maximum-line-length)
## Blank lines
* Surround top-level function and class definitions with two blank lines.
* Method definitions inside a class are surrounded by a single blank line.
* Extra blank lines may be used (sparingly) to separate groups of related functions. Blank lines may be omitted between a bunch of related one-liners (e.g. a set of dummy implementations).
### Reference: [PEP-8 Blank Lines](https://www.python.org/dev/peps/pep-0008/?#id21)
## Imports
* Imports should usually be on separate lines.
* Imports are always put at the top of the file, just after any module comments and docstrings, and before module globals and constants.
* Imports should be grouped in the following order:
* Standard library imports.
* Related third party imports.
* Local application/library specific imports.
### Reference: [PEP-8 Imports](https://www.python.org/dev/peps/pep-0008/?#imports)
# String Quotes

***

* Please use double-quoted strings
### Reference: [PEP-8 String Quotes](https://www.python.org/dev/peps/pep-0008/?#string-quotes)
# Whitespace in Expressions and Statements

***

Avoid extraneous whitespace in the following situations:

* Immediately inside parentheses, brackets or braces.

    Yes: `spam(ham[1], {eggs: 2})`  
    No:  `spam( ham[ 1 ], { eggs: 2 } )`
* Between a trailing comma and a following close parenthesis.

    Yes: `foo = (0,)`  
    No:  `bar = (0, )`
* Immediately before a comma, semicolon, or colon:

    Yes: `if x == 4: print x, y; x, y = y, x`  
    No:  `if x == 4 : print x , y ; x , y = y , x`
### Reference: [PEP-8 Whitespace in Expressions and Statements](https://www.python.org/dev/peps/pep-0008/?#whitespace-in-expressions-and-statements)

