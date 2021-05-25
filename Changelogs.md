# v1.3.0
- Added support for `bot_name` and `dev_name` queries on `/ai/response`.
- `get_ai_response()` take optional arguments `dev_name` and `bot_name` which determines Developer name and Bot name respectively. This is used in responses.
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