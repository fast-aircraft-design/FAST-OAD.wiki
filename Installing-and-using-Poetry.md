This page provides the basic usage of Poetry for this project.
For more info on Poetry, have a look at the [official site](https://python-poetry.org/docs/).

***
### Installation of Poetry
Simply follow instructions of the [official doc](https://python-poetry.org/docs/#installation).
If you have problem with the main method, the pipx method listed in alternatives should be preferred over pip to avoid unwanted dependencies in your Python environment.

*Note: If you installed poetry using the Windows Powershell and are using PyCharm, you will need to restart PyCharm (not only the Terminal) to have the `poetry` command available in the PyCharm Terminal.*

### Installing project dependencies ####

After cloning the repository, simply do `poetry install`. This command also has to be done each time the `poetry.lock` file has been changed.


### Updating project dependencies ####

Do `poetry update`, run the tests, and if all is OK, you can commit the `poetry.lock` file.


### Adding packages to the list of needed packages

* Packages needed for execution can be added with `poetry add <new_package>`.

* Packages needed for development can be added with `poetry add --dev <new_package>`.


These commands modify the `pyproject.toml` file and update the `poetry.lock` file.

*Note: Modifying manually the `pyproject.toml` file and running the `poetry update` works also.*


After completion, run the tests, and if all is OK, you can commit the `pyproject.toml` and `poetry.lock` files.

### Troubleshooting

In some rare case, dependency resolution might get slow or even stuck. In such case, clearing cache may greatly help:

```bash
poetry cache clear pypi --all
```