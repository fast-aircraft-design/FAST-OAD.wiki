This page provides the basic usage of pipenv for this project (assuming pipenv is already installed through pip). For more info on pipenv, run `pipenv --help` or go visit the [official site](https://pipenv.kennethreitz.org/en/latest/).

***
### 1. Installing project dependencies ####

- **prod**: `pipenv sync` : will install packages that are required for running the application

- **dev**: `pipenv sync --dev` : will install above packages + packages needed in development process (for testing, generating doc, ...)

***Note**: both commands install packages using information from `Pipfile.lock` (package list + version numbers)*

***
### 2. Adding packages to the list of needed packages

- **prod**: packages should be added to list `install_requires`in file `setup.cfg`

- **dev**: packages should be added to list `dev-packages`in file `Pipfile`

After both step, `Pipfile.lock` must be updated with `pipenv lock`. This operation will rewrite `Pipfile.lock`, with latest versions available, on the basis of the two above mentioned file.

Please keep in mind that **no install will be done unless step 1 is run again**.

**Additional information**: 
- packages can be added without modifying versions of existing packages with `pipenv lock --keep-outdated`*
- on the other side, **the lock operation with new versions and subsequent install can be done in one step with `pipenv update`** (with `--dev` or not)


