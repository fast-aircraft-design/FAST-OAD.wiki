This project uses [Ruff](https://docs.astral.sh/ruff/) for analyzing and auto-formatting all the Python code.

The GitHub test workflow uses Ruff to check coding rules and formatting, and to report as failure a bad formatting or incorrect coding practice.

To help enforce these formatting and coding rules, and having the diagnosis as soon as possible, it is highly recommended to automate the usage of Ruff in 2 ways: 

- usage of [pre-commit](https://pre-commit.com/), as instructed [here](https://github.com/fast-aircraft-design/FAST-OAD/wiki/Development-environment#setting-up-your-development-environment).
- Integration of Ruff [in your IDE](https://docs.astral.sh/ruff/editors/setup/).

### About pre-commit
To activate it, once dependencies are synchronized, `pre-commit install` should be run in a terminal.

Then, each time a Python file will be committed, Ruff will format it in an extremely consistent way, if needed. If any file needs formatting, the commit will fail, which is the way for pre-commit to avoid committing files that are modified without consent of user. Doing the commit operation again should succeed, as Ruff won't modify again the formatted files.

The commit will also fail if Ruff-enforced coding rules are not respected.

Though pre-commit is useful to ensure committed code has been ruffed (and also for automating other stuff), it is possible to get a smoother development workflow by using Ruff in the IDE, which can help to have successful commits at the first time. 

#### Interacting with pre-commit hook in PyCharm
The PyCharm commit window has several checkboxes that drive what is done before commit (and even after).  
- Of course, for pre-commit hook to work, checkbox "Run Git hooks" should be checked. This checkbox should appear and be already checked once `pre-commit install` is run.
- But an important thing is that **the checkbox "Reformat code" should be deactivated**. If you use the Ruff plugin and make so it is used in place of the PyCharm reformat, it will only do the job twice (in PyCharm commit checks and in pre-commit). In other cases, PyCharm may modify Python files in a way that does not match Ruff's way, then the pre-commit hook would run Ruff, that would format again the files, and the commit may be continuously stopped. 
- Checkboxes "Rearrange code" and "Cleanup" should not do any harm on Python files (AFAIU), so having them checked or not should not matter.
