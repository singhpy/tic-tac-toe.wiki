Welcome to the tic-tac-toe wiki!
The project is designed to explain and teach python concepts in fun way by developing a tic-tac-toe game. You may me wondering how can I became an expert in python by just developing a simple game so let me tell you that you are not going to develop a simple tic-tac-toe game but one with following features ( to cover all the concepts in python).

* A front end game interface developed in Tkinter
* Creating players profile - Exploring .....

Before we start lets quickly review the recommended way to write as per pep8.
Package - Should have short, all-lowercase names, avoid underscores here ( game
       Module - Should have short, all-lowercase names, underscores can be used
               Limit all lines to a maximum of 79 characters.
                docstrings or comments), the line length should be limited to 72 characters.
Use 4 spaces per indentation level
Surround top-level function and class definitions with two blank lines.
Method definitions inside a class are surrounded by a single blank line.
Imports should usually be on separate lines

Imports are always put at the top of the file, just after any module comments and docstrings, and before module globals and constants.

Imports should be grouped in the following order:

standard library imports
related third party imports
local application/library specific imports
You should put a blank line between each group of imports.

Module level "dunders" (i.e. names with two leading and two trailing underscores) such as __all__, __author__, __version__, etc. should be placed after the module docstring but before any import statements except from __future__ imports. Python mandates that future-imports must appear in the module before any other code except docstrings.

https://www.python.org/dev/peps/pep-0008/