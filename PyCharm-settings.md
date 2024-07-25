This page summarizes various PyCharm CE settings that are advised for the FAST-OAD project.
### Run configurations
### Commit settings
The PyCharm commit window has several checkboxes that drive what is done before commit (and even after).  
- Of course, for pre-commit hook to work, checkbox "Run Git hooks" should be checked. This checkbox should appear and be already checked once `pre-commit install` is run.
- But an important thing is that **the checkbox "Reformat code" should be deactivated**. If you use the Ruff plugin and make so it is used in place of the PyCharm reformat, it will only do the job twice (in PyCharm commit checks and in pre-commit). In other cases, PyCharm may modify Python files in a way that does not match Ruff's way, then the pre-commit hook would run Ruff, that would format again the files, and the commit may be continuously stopped. 
- Checkboxes "Rearrange code" and "Cleanup" should not do any harm on Python files (AFAIU), so having them checked or not should not matter.


![Commit settings](https://github.com/user-attachments/assets/672c0ab3-5619-4e3a-bdb4-e3532c777658)



### Ruff integration

[This page](https://docs.astral.sh/ruff/editors/setup/#pycharm) instructs the 2 ways to have Ruff integrated in PyCharm.

If you use the plugin, here are the recommended settings:

![image](https://github.com/user-attachments/assets/4e25085d-66d0-49f4-8c70-968d5b5d5a54)

### Copyright template
PyCharm can add/update copyright texts. This can be done in Settings>Editor>Copyright>Copyright profiles:
- click the "+" button, enter `FAST-OAD_GPL3` as name
- In Copyright text, put following text:
  ```
  This file is part of FAST-OAD : A framework for rapid Overall Aircraft Design
  Copyright (C) $today.year ONERA & ISAE-SUPAERO
  FAST is free software: you can redistribute it and/or modify
  it under the terms of the GNU General Public License as published by
  the Free Software Foundation, either version 3 of the License, or
  (at your option) any later version.
  This program is distributed in the hope that it will be useful,
  but WITHOUT ANY WARRANTY; without even the implied warranty of
  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
  GNU General Public License for more details.
  You should have received a copy of the GNU General Public License
  along with this program.  If not, see <https://www.gnu.org/licenses/>.
  ```
- Going one level up in settings (Settings>Editor>Copyright), ensure `FAST-OAD_GPL3` is selected as "Default project copyright"

### Plugins