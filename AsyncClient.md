Represent an async client. This is same as `randomstuff.Client` but this is suitable for async usage.

## Parameters
|Parameters|
|:--------:|
|   `key`  |
| `version`|
| `suppress_warnings`|
----

### `key`
**Type:** `str`

Your API authentication key. Get it from [here](https://api.pgamerx.com/register)

----
### `version`

**Type:** `str`
The version of API to use. This is by default set to `"3"` and is recommended to be set to `"3"` for general usage!

----

### `suppress_warnings`
**Type:** `bool`

If this is set to `True`, You won't get any console warnings. This does not suppress errors. It is set to `False` by default.

----

## Methods
|      Methods       |
|:------------------:|
| `get_ai_response`  |
|    `get_image`     |
|     `get_joke`     |

----

### `get_ai_response()`

**_This function is a coroutine._**

Gets random AI response.

#### Arguments
**`(str) message`**: The message to which the response is required. 

**`(str) (optional) lang`**: The language in which the response is required. This is `en` (English) by default.

**`(str) (optional) type`**: The type of response. Can be `stable` or `unstable`. It is recommended to use `stable` .

**`(str) (optional) plan`**: Plan to use. Use this only when you have bought a paid plan otherwise it will raise `unauthorized` error. (Unsupported with version 2.)

**`(str) (optional) bot_name`**: The bot's name. This is used in responses. For example if query is "What is your name?" it will return "My name is [BOT_NAME]". By default it is "RSA". ***Supported in v3 only***

**`(str) (optional) dev_name`**: The developer's name. This is used in responses. For example if query is "Who is your creator?" it will return "I was created by [DEV_NAME]". By default it is "PGamerX". ***Supported in v3 only***

#### Returns
The response as a string.

#### Return type
`str`

#### Raises
**`randomstuff.AuthError`**: The API key was invalid

**`randomstuff.VersionError`**: The plan isn't supported on v2

**`randomstuff.PlanError`**: The plan name isn't valid

----

### `get_image()`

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

### `get_joke()`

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
