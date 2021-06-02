# v1.3.2
- Added initial support for v4 beta
- `get_ai_response_beta()` argument added with different parameters names as default method. This is use able only with v4 beta. See [this](https://github.com/nerdguyahmad/randomstuff.py/wiki/get_ai_response_beta)
- get_joke methods in both Client and AsyncClient classes now return correct link.
- Warning added for v4 beta.

----

# v1.3.1
- Added support for `unique_key` query on `/ai/response`.
- `get_ai_response()` take optional argument `unique_id` which is used to chat with a certain key. See [Unique Key]() page for more info.
- New module `randomstuff.utils`
- `utils.generate_unique_id` is a new method used to generate secure unique IDs.

----

# v1.3.0
- Added support for `bot_name` and `dev_name` queries on `/ai/response`.
- `get_ai_response()` take optional arguments `dev_name` and `bot_name` which determines developer name and bot name respectively.
- Added warnings.
- You are now warned when initialising client with `version='2'`.
- Add `suppress_warnings` optional argument in clients that determines whether you get console warnings or not.

----

# v1.2.2
- All methods and classes now raise `errors.AuthError` when invalid API key is passed.
- Same for unauthorised plan in `get_ai_response()`

----

# v1.2.1
- `get_joke()` works properly now. 

----

# v1.2.0
- Add support for v2
- `Client` and `AsyncClient` now take `version` argument that determines the API version
- Added support for plans
- `get_ai_response()` now takes `plan` argument which determines the plan to use.

----

# v1.0.2
- Fixed minor bugs

----

# v1.0.1
- Initial Release

----