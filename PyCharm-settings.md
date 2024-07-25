This page summarizes various PyCharm CE settings that are advised for the FAST-OAD project.
### Run configurations
### Commit settings
### Ruff integration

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