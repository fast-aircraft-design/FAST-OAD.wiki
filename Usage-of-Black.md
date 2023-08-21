[Black](https://github.com/psf/black) and [pre-commit](https://pre-commit.com/) are used for auto-formatting all the Python code.

To activate it, once dependencies are synchronized, `pre-commit install` should be run in a terminal.

Then, each time a Python file will be committed, Black will format it in an extremely consistent way, if needed. If any file need formatting, the commit will fail, which is the way for pre-commit to avoid committing files that are modified without consent of user. Doing the commit operation again should succeed, as Black won't modify again the formatted files.

### About PyCharm
#### Interaction with pre-commit hook
The PyCharm commit window has several checkboxes that drive what is done before commit (and even after).  
- Of course, for pre-commit hook to work, checkbox "Run Git hooks" should be checked. This checkbox should appear and be already checked once `pre-commit install` is run.
- But the really important thing is that **the checkbox "Reformat code" must be deactivated**. If not, PyCharm will always modify Python files in a way that does not match Black's way, then the pre-commit hook will run Black, that will format again the files, and the commit will always be stopped.
- Checkboxes "Rearrange code" and "Cleanup" should not do any harm on Python files (AFAIU), so having them checked or not should not matter.

#### Usage of Black as external tool
PyCharm 2023.2 includes [integration of Black](https://www.jetbrains.com/help/pycharm/2023.2/reformat-and-rearrange-code.html#format-python-code-with-black) (use the "package" execution mode if you want to use the installed Black version from your working environment).
Also, please note that the settings in the configuration window are project-specific.

For previous versions, Black documentation explains very well [how to have Black running inside PyCharm](https://black.readthedocs.io/en/stable/integrations/editors.html#pycharm-intellij-idea).  
**Suggestion:** Use `$PyInterpreterDirectory$/black` in the "Program" field to ensure using the installed Black from your project environment.
