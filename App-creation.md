# ACOS App creation tutorial
The ACOS is a platform you can create softwares on, and to do so, there are two ways, the second being preferred.

## What every app needs to have
To create an app for ACOS, you need at least a bit of Python.

### The APIs
There are two APIs for app creation you can and *should* import : the `software_api` and the `webapp_generator`.

To import one of these, type at the beginning of your code one of the following lines : 
```python
from .. import software_api
from .. import wepapp_generator
```

You can also import them as something else, although not recommended : 
```python
from .. import software_api as s_api
from .. import wepapp_generator as w_gen
```

To use any of the functions they grant access to, just type `<api_name>.<function>([params])`.

**Software API documentation : [at this wiki page](https://github.com/megat69/ACOS_Apps/wiki/Software-API)**

### Required vars
A few variables are needed for the app to work.

**`app_icon`** : The relative path to the app icon.<br/>
**`software_name`** : The name of the software, its title.<br/>
**`software_dir`** : The name of the folder where the file is in. It is also the name of the file.<br/>
**`min_size`** : The minimum size of the window, as a tuple like `(width, height)` or `None`.<br/>
**`max_size`** : The maximum size of the window, as a tuple like `(width, height)` or `None`.<br/>
**`default_size`** : The default size of the window, as a tuple like `(width, height)` or `None`.<br/>