## Alternative method to active the extension
Edit the /nbconfig/notebook.json file to include the following:
```json
{                                
  "load_extensions": {          
    "vim_binding/vim_binding": true
  }                                
}  
```
To check where notebook.json is located, run the following in python:
```python
from jupyter_core.paths import jupyter_config_dir
import os.path
fname = os.path.join(jupyter_config_dir(), 'nbconfig/notebook.json')
print fname
```