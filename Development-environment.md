Here are important information for any contributor to the project:

***
### Setting up your development environment:
1. Install [Python 3.10](https://www.python.org/downloads/) or higher (3.14 recommended)
1.  Install the dependency and package management tool [Poetry](https://python-poetry.org/docs/) and/or have a look at our [[dedicated wiki page|Installing-and-using-Poetry]]
1. [Clone](https://help.github.com/en/articles/cloning-a-repository) the Github repository
1. Being at root of the project folder, do `poetry install` to create a virtual environment (see note 1 below) and install all required packages
1. Install [pre-commit](https://pre-commit.com) hooks with `pre-commit install`

> Note 1: In the default configuration, Poetry will create the virtual environment in the folder `user_profile/.cache/pypoetry/virtualenvs`. If you are using [PyCharm CE](https://www.jetbrains.com/pycharm/download/), do not forget to add this virtual environment as your _"Project Interpreter (Existing environment)"_.
>
> Note 2: Project dependencies may vary from time to time. When switching to another commit, doing `poetry install` ensures your environment is set properly.

***
### Project structure
At root of the project folder:
- project configuration is in `./pyproject.toml` (including dependencies)
- sources are in `./src/`, with unit tests
- other tests are in `./tests/`

***
### Running tests
In a terminal, being at root of the project folder, run `python setup.py test`
- It will run all tests and provide results and a code coverage summary
- Detailed coverage report will be available at `./htmlcov/index.html`

#### Debug mode
Using coverage report prevents debugger to work correctly. It will stop to no break point.

If debug mode is needed, coverage report can be deactivated using pytest option `--no-cov`, meaning tests should be run using `python setup.py test --addopts --no-cov` (combined with your usual way to launch debug mode)


#### Using PyCharm
The folder `.PyCharmRunConfs` contains run configurations that PyCharm should automatically detect. This will allow to run tests from the "Run" menu.

***
### Testing command line scripts
Scripts are made available as soon as `poetry install` has been run.

The created command line executables are listed in the `pyproject.toml`, section `[tool.poetry.scripts]`

***
### Building documentation
- In a terminal, being in `docs` folder, run `make html`
- HTML doc will be available at `./build/sphinx/html/index.html`

Alternatively you can run `poetry run sphinx-build -b html docs docs/_build/html`

##### Using PyCharm
Doc can also be built using the run configuration _"sphinx html doc build"_ or _"sphinx-build -b html docs build"_.
