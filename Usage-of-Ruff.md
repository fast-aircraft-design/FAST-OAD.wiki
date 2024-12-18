This project uses [Ruff](https://docs.astral.sh/ruff/) for analyzing and auto-formatting all the Python code.

The GitHub test workflow uses Ruff to check coding rules and formatting, and to report as failure a bad formatting or incorrect coding practice.

To help enforce these formatting and coding rules, and having the diagnosis as soon as possible, it is highly recommended to automate the usage of Ruff in 2 ways: 

- Usage of [pre-commit](https://pre-commit.com/), as instructed [[here|Development-environment#setting-up-your-development-environment]].
- Integration of Ruff [in your IDE](https://docs.astral.sh/ruff/editors/setup/).

**Important**: this project actually uses the default options of Ruff at a fixed version to enforce compatibility. The only non-default rule used by the project is the line length parameter. Have a look at the `pyproject.toml` to see the settings that are currently used.

### About pre-commit
To activate it, once dependencies are synchronized, `pre-commit install` should be run in a terminal.

Then, each time a Python file will be committed, Ruff will format it in an extremely consistent way, if needed. If any file needs formatting, the commit will fail, which is the way for pre-commit to avoid committing files that are modified without consent of user. Doing the commit operation again should succeed, as Ruff won't modify again the formatted files.

The commit will also fail if Ruff-enforced coding rules are not respected.

Though pre-commit is useful to ensure committed code has been ruffed (and also for automating other stuff), it is possible to get a smoother development workflow by using Ruff in the IDE, which can help to have successful commits at the first time.

If you use PyCharm, you may want to take a look at these items about [[precommit settings|pycharm-settings#precommit-settings]] and [[Ruff integration|pycharm-settings#ruff-integration]].

If you prefer to work on VS Code instead, you should install the official [pre-commit](https://marketplace.visualstudio.com/items?itemName=elagil.pre-commit-helper) and [Ruff](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff) extensions. The ruff setup to perform format on save can be enabled by adding that snippet into your workspace settings file:
```
{
"[python]": {
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "charliermarsh.ruff",
        "editor.codeActionsOnSave": {
            "source.organizeImports": "explicit"
        }
    },
}
```