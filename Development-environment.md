Here are important information for any contributor to the project

### Setting up your development environment:
- Have a [Python 3.7](https://www.python.org/downloads/) (or later) installation ready.
- [Clone](https://help.github.com/en/articles/cloning-a-repository) the Github repository
- Install a [Python virtual environment](https://docs.python.org/3/library/venv.html) (some IDEs like [PyCharm CE](https://www.jetbrains.com/pycharm/download/) make this step [very straight-forward](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html))
- In a terminal, being at root of the project folder, run `python setup.py develop`. This will install all the needed dependencies and makes things ready for all other tasks.

### Project structure
At root of the project folder:
- project configuration is in `./setup.cfg` (including dependencies)
- sources are in `./src/`
- tests are in `./tests/`

### Running tests
In a terminal, being at root of the project folder, run `python setup.py test`
- It will run all tests and provide results and a code coverage summary
- Detailed coverage report will be available at `./htmlcov/index.html`

***Side note**: [`pytest`](https://docs.pytest.org/en/latest/) is used as test framework. As it is not a dependency of the project, it will not be installed in your environment, but the `python setup.py test` will make it available for tests anyway. Therefore, having `import pytest` in some test modules will be shown as an error in some IDE, without preventing tests from actually runnning. You may make your IDE happy again by manually doing `pip install pytest`. Please DO NOT add `pytest` as dependency in `setup.cfg`*

### Building documentation
- At first time, do `pip install sphinx`
- In a terminal, being at root of the project folder, run `python setup.py docs`
- HTML doc will be available at `./build/sphinx/html/index.html`

#### Docstring

class MyClass():

    """Class example.
        
        Attributes
        ----------
        my_attribute: float
                    The attribute of my class
        
        Example
        -------
        save parameters m and k:
            >>> my_class = MyClass(my_attribute=5.0)
            >>> print(my_class.my_attribute)
            5.0
        
        Note
        ----
        This is a basic example of a docstring (to be discussed!).
    
    """

The structure of this project has been initialized using PyScaffold, which makes the project ready for using [setuptools](https://pypi.org/project/setuptools) and other useful things.
For more information on the configuration , please see the [PyScaffold PyPI page](https://pypi.org/project/PyScaffold).

