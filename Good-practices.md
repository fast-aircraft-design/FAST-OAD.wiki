This page aims at highlighting the main good practices that should be applied to this project.

## Git workflow
[Github flow](https://guides.github.com/introduction/flow/) applies. Simply speaking, each new development should be made in a new branch, that will be merged in master when it is functional.

**The master branch should always be in a functional, bug-free, state.**

## Code
### Python coding rules
For **coding style**, [PEP8](https://www.python.org/dev/peps/pep-0008/) should be applied as much as possible. Please use [Pylint](https://www.pylint.org/) to check your code (it will be automated later through CI).

Usage of [type hints](https://docs.python.org/3/library/typing.html) is strongly advised.

**Docstrings** should be formatted using [reStructuredText](http://docutils.sourceforge.net/rst.html), as recommended in [PEP287](https://www.python.org/dev/peps/pep-0287/). Nice examples are provided in the [Sphinx RTD tutorial](https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html). References should be cited as described [[here|how-to-cite]].

### Tests and coverage
Used testing framework is [pytest](https://docs.pytest.org/en/latest/). Running test and building coverage report is described [[here|development-environment]]).

About needed code coverage, here is some [good insight](https://www.artima.com/forums/flat.jsp?forum=106&thread=204677), but 80% is a good start ;)
