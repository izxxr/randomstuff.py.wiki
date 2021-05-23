Represent an async client. This is same as `randomstuff.Client` but this is suitable for async usage.

## Parameters
|Parameters|
|:--------:|
|   `key`  |
| `version`|
----

### `key`
**Type:** `str`

Your API authentication key. Get it from [here](https://api.pgamerx.com/register)

----
### `version`

**Type:** `str`
The version of API to use. This is by default set to `"3"` and is recommended to be set to `"3"` for general usage!

----

## Methods
|      Methods       |
|:------------------:|
| `get_ai_response`  |
|    `get_image`     |
|     `get_joke`     |

----

### `get_ai_response(message: str, lang: str = 'en' type: str = 'stable', plan: str = None)`

**_This function is a coroutine._**

Gets random AI response.

#### Arguments
**`(str) message`**: The message to which the response is required. 

**`(str) (optional) lang`**: The language in which the response is required. This is `en` (English) by default.

**`(str) (optional) type`**: The type of response. Can be `stable` or `unstable`. It is recommended to use `stable` .

**`(str) (optional) plan`**: Plan to use. Use this only when you have bought a paid plan otherwise it will raise `unauthorized` error. (Unsupported with version 2.)

#### Returns
The response as a string.

#### Return type
`str`

#### Raises
**`randomstuff.AuthError`**: The API key was invalid

**`randomstuff.VersionError`**: The plan isn't supported on v2

**`randomstuff.PlanError`**: The plan name isn't valid

----

### `get_image(type: str = 'any')`

**_This function is a coroutine._**

Gets random image.

#### Arguments
**`(str) type`**: The type of image required.
|     Image Types    |
|:------------------:|
|        `any`       |
|        `aww`       |
|        `duck`      |
|        `dog`       |
|        `cat`       |
|        `memes`     |
|      `dankmemes`   |
|  `harrypottermemes`|
|        `holup`     |
|        `art`       |
|      `facepalm`    |


#### Returns
The link of image.

#### Return type
`str`

#### Raises
**`randomstuff.AuthError`**: The API key was invalid

----

### `get_joke(type: str = 'any')`

**_This function is a coroutine._**

Gets random joke.

#### Arguments
**`(str) type`**: The type of joke required.
|     Image Types    |
|:------------------:|
|        `any`       |
|        `pun`       |
|        `dev`       |
|       `spooky`     |


#### Returns
The required joke as a `Joke` object.

#### Return type
`randomstuff.Joke`

#### Raises
**`randomstuff.AuthError`**: The API key was invalid

----

### `close()`

**_This function is a coroutine._**

Closes a session
