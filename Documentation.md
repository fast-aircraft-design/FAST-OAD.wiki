### Building documentation locally

With uv, first make sure you have installed the documentation dependencies `uv sync --groups doc`

- In a terminal, being in `docs` folder, run `make html`
- HTML doc will be available at `./build/sphinx/html/index.html`

Alternatively, in a terminal being at the root of the project, you can run `poetry run sphinx-build -b html docs docs/_build/html`, you can replace `poetry run` with `uv run`.

##### Using PyCharm
Doc can also be built using the run configuration _"sphinx html doc build"_ or _"sphinx-build -b html docs build"_.

### Building documentation online documentation

The documentation is built automatically at each release.

For branch specific documentation, it has to be built manually from readthedocs app. You need an account for that.

Go to https://app.readthedocs.org/projects/fast-oad/ , click on `add version` and select the name of the branch for which you want to build the documentation. By default, only the doc of the official releases are visible, so select options `active` and `hidden`. Click on `update version` to start building the associated doc. Once ready, you can retrieve the link to the documentation associated with the selected branch and share it in PR for exemple.