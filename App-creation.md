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

### Required functions
#### `on_app_launch`
Function syntax : 
```python
on_app_launch(frame:tk.Frame, width:int=100, height:int=100)
```

This function will be called when the app gets launched.

You should fill it with your app's GUI content.

***Parameters***<br/>
**`frame`** : this parameter is your app's frame. You can basically use it as any tkinter frame.<br/>
**`width`** : The frame's width.<br/>
**`height`** : The frame's height.<br/>

#### `on_file_open`
Function syntax : 
```python
on_file_open(path)
```
With `path` being the path to the file.

This function tells you when a file should be opened in your app.

## The two ways of making an app
To create your app, there are two ways :
- You create it with Python ;
- You create a webapp.

If you want to create a regular app, you should use the python tkinter module.

Otherwise, you can use the previously defined wepapp_generator API.

Just add this function inside your `on_app_launch` function : 
```python
webapp_generator.launch(frame, "<YOUR APP URL>")
```

Still, it will freeze if there is no connection available.

If you want to avoid that : 
```python
	if software_api.test_connection() is True:
		if "no_connection_title" in globals():
			globals()["no_connection_title"].pack_forget()
			globals()["no_connection_title"].destroy()
			globals()["no_connection_subtitle"].pack_forget()
			globals()["no_connection_subtitle"].destroy()

		# Launching webapp
		webapp_generator.launch(frame, "<YOUR WEBAPP URL>")

	else:
		if not "no_connection_title" in globals():
			globals()["no_connection_title"] = tk.Label(
				frame,
				text = "Oh No !",
				font = ("Impact", 22)
			)
			globals()["no_connection_title"].pack()
			globals()["no_connection_subtitle"] = tk.Label(
				frame,
				text = "Sounds like no connection is available...",
				font = ("Impact", 14)
			)
			globals()["no_connection_subtitle"].pack()
		# Testing again
		frame.after(5000, on_app_launch, frame, width, height)
```