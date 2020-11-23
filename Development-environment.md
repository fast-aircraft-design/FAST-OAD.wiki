Here are important information for any contributor to the project

***
### Setting up your development environment:
- Have a [Python 3.7](https://www.python.org/downloads/)
- Install the dependency and package management tool [Poetry](https://python-poetry.org/docs/) and/or have a look at our [[dedicated wiki page|Installing-and-using-Poetry]]
- [Clone](https://help.github.com/en/articles/cloning-a-repository) the Github repository
- Being at root of the project folder, do `poetry install` to create a virtual environment* and install all required packages

*Note 1: In the default configuration, Poetry will create the virtual environment in the folder `user_profile/.cache/pypoetry/virtualenvs`. If you are using [PyCharm CE](https://www.jetbrains.com/pycharm/download/) do not forget to add this virtual environment as your Project Interpreter (Existing environment) **AND** for your Run Configurations (e.g. tests).

***
### Project structure
At root of the project folder:
- project configuration is in `./setup.cfg` (including dependencies)
- sources are in `./src/`
- tests are in `./tests/`

***
### Running tests
In a terminal, being at root of the project folder, run `python setup.py test`
- It will run all tests and provide results and a code coverage summary
- Detailed coverage report will be available at `./htmlcov/index.html`

#### Debug mode
Using coverage report prevents debugger to work correctly. It will stop to no break point.

If debug mode is needed, coverage report can be deactivated using pytest option `--no-cov`, meaning tests should be run using `python setup.py test --addopts --no-cov` (combined with your usual way to launch debug mode)
***
### Testing command line scripts
Scripts can be made available by running `python setup.py install_scripts`.

The created command line executables are listed in `setup.cfg`, section `[options.entry_points]`

***
### Building documentation
- In a terminal, being at root of the project folder, run `python setup.py docs`
- HTML doc will be available at `./build/sphinx/html/index.html`

### For more info
The structure of this project has been initialized using PyScaffold, which makes the project ready for using [`setuptools`](https://pypi.org/project/setuptools) and other useful things.
For more information on the configuration , please see the [PyScaffold PyPI page](https://pypi.org/project/PyScaffold).

Usage of [`pipenv`](https://docs.pipenv.org/en/latest/) as been added on top of `setuptools`. Reasons for that are well explained [here](https://realpython.com/pipenv-guide/#is-pipenv-worth-checking-out).