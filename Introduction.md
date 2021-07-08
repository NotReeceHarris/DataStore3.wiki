# Installation
## Roblox
### Import
1. go to [https://www.roblox.com/library/7062622838](https://www.roblox.com/library/7062622838) and click on `Get`
2. In studio just import the model and move the content into `ServerScriptService`
3. Enter your details into `Script` that's within the `DataStore3` model
### Manual
1. [Copy](https://raw.githubusercontent.com/NotReeceHarris/DataStore3/main/roblox/DataStore3Library.lua) and Paste the library code within your `ServerScriptService` as a `ModuleScript` rename the ModuleScript to `DataStore3Libary`
2. Create a script file and copy paste the following.
```lua
local DataStore3 = require(game:GetService("ServerScriptService").DataStore3Libary);

local url = ""       -- Database hostname eg. (IPV4, URL) [DO NOT INCLUDE HTTP:// OR WWW.]
local apiKey = ""    -- Key used to access database
local username = ""  -- Database owner username (not roblox username)

local Players = game:GetService("Players")
```
Fill out the details needed above and continue to right your script below.
## Server
