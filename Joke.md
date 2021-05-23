Represent a joke. It is usually returned in `get_joke()` method.

## Attributes
|   Attributes  |
|:-------------:|
|   `category`  |
|     `type`    |
|     `joke`    |
|    `flags`    |
|     `id`      |
|     `safe`    |
|     `lang`    |

----

### `category`
**Type:** `str`

The category of the joke. It is the type of joke that was specified in `get_joke()` method.

----

### `type`
**Type:** `str`

The type of joke. Can either be `single` or `twopart`.

----

### `joke`
**Type:** `str` OR `dict`

The main joke. This can either be a dictionary or string depending on the type of joke. If the type is single, This will be string. If the type is twopart this will be a dictionary with two keys `setup` and `delivery`.

----

### `flags`
**Type:** `randomstuff.Flags`

The `randomstuff.Flags` objects for the flags joke has. See [this](https://github.com/nerdguyahmad/randomstuff.py/wiki/Flags) for more info

----

### `id`
**Type:** `int`

The unique ID of the joke.

----

### `safe`
**Type:** `bool`

Determines if the joke is marked as safe or not. This is True if the joke is safe.

----

### `lang`
**Type:** `str`

The language of joke. It is usually `en`
