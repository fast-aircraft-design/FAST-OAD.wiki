(WIP)

### Setting up your development environment:
You will need a Python 3.5 (or later) installation.
- [Clone](https://help.github.com/en/articles/cloning-a-repository) the Github repository
- Install a [Python virtual environment](https://docs.python.org/3/library/venv.html) (some IDE like [PyCharm CE](https://www.jetbrains.com/pycharm/download/) makes this step [very straight-forward](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html))
- In a terminal, being at root of the project folder, run `python setup.py develop`. This will install all the needed dependencies and makes things ready for all other tasks.

### Project structure
- project configuration is in `./setup.cfg` (including dependencies)
- sources are in `./src/`
- tests are in `./tests/`



This project structure has been initialized using PyScaffold, which makes the project ready for using [setuptools](https://pypi.org/project/setuptools) and other useful things.

The [PyScaffold PyPI page](https://pypi.org/project/PyScaffold) sums up the main commands. For more complete info, see the [PyScaffold homepage](https://pyscaffold.org/en/latest/)

