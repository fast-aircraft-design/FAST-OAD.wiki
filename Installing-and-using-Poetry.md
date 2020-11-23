This page provides the basic usage of Poetry for this project.
For more info on Poetry, have a look at the [official site](https://python-poetry.org/docs/).

***
### 1. Installation of Poetry
Simply follow instructions of the [official doc](https://python-poetry.org/docs/#installation).
If you have problem with the main method, the pipx method listed in alternatives should be preferred over pip to avoid unwanted dependencies in your Python environment.

*Note: If you installed poetry using the Windows Powershell and are using PyCharm, you will need to restart PyCharm (not only the Terminal) to have the `poetry` command available in the PyCharm Terminal.*

### 2. Installing project dependencies ####

After checkout, simply do `poetry install`


### 3. Updating project dependencies ####

Do `poetry update`, run the tests, and if all is OK, you can commit the `poetry.lock` file.


### 4. Adding packages to the list of needed packages

* Packages needed for execution can be added with `poetry add <new_package>`.

* Packages needed for development can be added with `poetry add --dev <new_package>`.


These commands modify the `pyproject.toml` file and update the `poetry.lock` file.

*Note: Modifying manually the `pyproject.toml` file and running the `poetry update` works also.*


After completion, run the tests, and if all is OK, you can commit the `pyproject.toml` and `poetry.lock` files.

#### *Important note: we have not yet moved to Poetry for the packaging phase, so during this transition phase, non-dev dependencies should still be listed in `setup.cfg`file*

