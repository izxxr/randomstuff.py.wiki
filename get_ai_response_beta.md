Gets random AI response from beta endpoint.

[WARNING] v4 is a beta version with entirely different endpoint and parameters. Consider using v3 for general use.

***This doesn't support plans.***

#### Arguments
**`(str) message`**: The message to which the response is required. 

**`(str) (optional) uid`**: This is used to chat with certain ID. This means if you are using a certain ID, It will save your details like if you say your name etc. If you don't pass this in it stores everything to your API key anyway. 

**`(str) (optional) language`**: The language in which the response is required. This is `en` (English) by default.

**`(str) (optional) server`**: The server from which the response should be obtained. Please see the table below

**`(str) (optional) bot`**: The bot's name. This is used in responses. For example if query is "What is your name?" it will return "My name is [BOT_NAME]". By default it is "RSA".

**`(str) (optional) master`**: The developer's name. This is used in responses. For example if query is "Who is your creator?" it will return "I was created by [DEV_NAME]". By default it is "PGamerX".

|  Server   |                      Description                               |
|:---------:|:--------------------------------------------------------------:|
|  primary  |                     The main server.                           |
|  backup   | Since this is a beta, this is backup server if primary is down. Doesn't support any language other then English.|
|  unstable | The unstable server, Responses are very unstable in this one.  Doesn't support any language other then English. |



#### Returns
The response as a string.

#### Return type
`str`

#### Raises
**`randomstuff.AuthError`**: The API key was invalid

**`randomstuff.VersionError`**: The version is not initialised as `"4"`

----