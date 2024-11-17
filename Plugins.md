# Plugins
## Why
Plugins add extra functions to CRYPT in the form of "Encoders", "Decoders", & "Brute Forcers". Users can develop their own plugins without the need to rely on me to include more functions in `cipher.py`.

## Structure
- All plugins are read from `/modules/plugins/` path
- Each plugin must have its own directory
- a Plugin's file structure, in its simplest form would be like this:
    - an `info.yaml` file
    - a python script containing the plugin's class
    - There might additional files used by the script

## Development
All plugins should have the following imports in their main script
```python
from modules.parent import Cipher
from ruamel.yaml import YAML
# The First imports Cipher class for inheritance
# The Second imports YAML parser

y = YAML(typ="safe")
with open("modules/plugins/PLUGIN_FOLDER/info.yaml") as f:
    info = y.load(f)
del y
# Then it should loud it's "info.yaml"
# Replace PLUGIN_FOLDER with actual plugin's folder
```
