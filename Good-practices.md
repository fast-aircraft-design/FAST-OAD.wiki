This page aims at highlighting the main good practices that should be applied to this project.


## Code
### Python coding rules
For **coding style**, [PEP8](https://www.python.org/dev/peps/pep-0008/) should be applied as much as possible. The exception is that we authorize line length up to 100 characters.  
Code formatting is enforced with [[Ruff|usage-of-ruff]]. So is coding style (partly).
Code quality is checked with [Codacy](https://app.codacy.com/gh/fast-aircraft-design/FAST-OAD/dashboard). A report will be generated for each pull request, but can also be asked for any branch.

Usage of [type hints](https://docs.python.org/3/library/typing.html) is strongly advised.

**Docstrings** should be formatted using [reStructuredText](http://docutils.sourceforge.net/rst.html), as recommended in [PEP287](https://www.python.org/dev/peps/pep-0287/). Nice examples are provided in the [Sphinx RTD tutorial](https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html). References should be cited as described [[here|how-to-cite]].

### Tests and coverage
Used testing framework is [pytest](https://docs.pytest.org/en/latest/). Running tests and building coverage report is described [[here|development-environment]].

Though the coverage status can be checked locally, it is also available in [Codecov](https://app.codecov.io/gh/fast-aircraft-design/FAST-OAD).

If you look for some insight about test writing, you might find it [here](http://www.agitar.com/downloads/TheWayOfTestivus.pdf)
And here is a follow-up about [test coverage](https://www.artima.com/forums/flat.jsp?forum=106&thread=204677) (enjoy! 😉).

## Online reports
As stated above, we use Codecov](https://app.codecov.io/gh/fast-aircraft-design/FAST-OAD) and [Codacy](https://app.codacy.com/gh/fast-aircraft-design/FAST-OAD/dashboard) to analyze test coverage and code quality.

### Test coverage
[Codecov](https://app.codecov.io/gh/fast-aircraft-design/FAST-OAD) provides the coverage report for each pushed branch

### Code quality
[Codacy](https://app.codacy.com/gh/fast-aircraft-design/FAST-OAD/dashboard) does not check branches, unless explicitly asked. In that case, each commit will be analyzed separately. But when a pull request is created, Codacy analyzes the impact of the whole branch, which is easier to deal with. Therefore, a good way to have Codacy report is by creating a draft pull request. This can be done even before a branch is considered finished. The only drawback is that GitHub sends notifications about any pushed change in a pull request, draft or not, but it is acceptable. 

*As any linting tool, Codacy can sometimes be be wrong. In that case, the developer should simply ignore the advice. If the reviewer agrees, he will tell Codacy to ignore the corresponding problem, and trigger a new analysis so that Codacy shows a green flag.*


## Git workflow
[Github flow](https://guides.github.com/introduction/flow/) applies. Simply speaking, each new development should be made in a new branch, that will be merged in master when it is functional.

**The `master` branch should always be in a functional state.**

In a detailed way, the steps for developing a new feature should be:
1. The developer creates a new branch with a meaningful name.
2. The developer commits the needed modifications, and pushes them regularly on the server.
3. The developer creates a **draft** pull request, at the end of the development, or before.
4. The developer checks reports for test coverage and code quality, and amends code if needed.
5. The developer declares the pull request "ready fo review".
6. The reviewer(s) provide(s) feedback. If changes are required, steps 2, 4, 5, and 6 happen again.
7. Once the pull request is approved, it is merged in `master` branch.
