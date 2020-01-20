Here are important information for any contributor to the project

***
### Setting up your development environment:
- Have a [Python 3.7](https://www.python.org/downloads/) (or later) installation ready, with the latest version of pipenv install (`pip install --upgrade pipenv`)
- [Clone](https://help.github.com/en/articles/cloning-a-repository) the Github repository
- Being at root of the project folder, do `pipenv update --dev` to create a virtual environment and install all required packages (some more info on pipenv is available [[here|using-pipenv]])

*Note 1: If you are using [PyCharm CE](https://www.jetbrains.com/pycharm/download/), provided you have done [some settings](https://www.jetbrains.com/help/pycharm/pipenv.html), the IDE will create the pipenv environment when first opening the project after cloning, and will propose to install required packages at first opening of a Python file. You might need to update the PipFile.lock file and install potential new dependencies (due to your OS for example) using `pipenv update --dev` after PyCharm has created the virtual environment.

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