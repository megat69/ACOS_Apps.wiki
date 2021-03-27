# The software API
This section concerns the functions granted by the software API.

## The variables
### REGISTRY
The registry is the json file that gives access to all the variables that make the ACOS run.

Accessed using `software_api.REGISTRY`, structured as a JSON file.

### OS Version
The current version of the OS.<br/>
`software_api.os_version`

### Current connected user
The current connected user.<br/>
`software_api.current_user`

## The functions
### notify
The notify function allows you to send a push notification to the user.

Syntax : `software_api.notifiy(title, text)`

`title` : The title of the notification, generally the `software_name` var.<br/>
`text` : The main notification content.

### destroy_all_widgets
Destroys all the widgets in the given frame.

### recreate_string
Recreates a string from a list or a tuple, and lets you choose the character in between.

Syntax : 
```python
recreate_string(variable: (list, tuple), char_in_between: str = "")
```

### remove_suffix
Removes a suffix at the end of the a string, if a condition is respected.

```python
remove_suffix(variable: str, condition: bool = True, chars_amount: int = 1)
```

`condition` being a regular condition. If not set, will remove the suffix at any time.
`chars_amount` is the number of chars to remove at the end of the string.

### remove_prefix
Does the exact same with as `remove_suffix`, but with the prefix.

### test_connection
Function with no paramters, test if the computer has some connection available.