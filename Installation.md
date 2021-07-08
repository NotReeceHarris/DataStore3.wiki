## Video Guide
<p align="center">
<a href="https://www.youtube.com/channel/UC6XtKN03AnWbN60ZJ-tQhVw"><img src="https://i.imgur.com/jZ3g5Df.jpg" width="500"></a>
</p>

## Server
### Prerequisites
* [Python 3](https://www.python.org/downloads/)
* [git](https://git-scm.com/)
* [Port Foward Port 80](https://portforward.com/guides.htm)
## Setup
0. Install and follow all the setup guides for the Prerequisites
1. Create a new directory
2. Open a terminal in that directory (if you are using windows just type cmd in the file explorer)
> ![ ](https://i.imgur.com/unNoqLu.gif)
3. Type the following commands
```bash
git clone https://github.com/NotReeceHarris/DataStore3.git
```
```bash
cd DataStore3/server
```
```bash
pip install -r requirements.txt --no-warn-script-location
```
4. Configure your `config.json` file (DO NOT COPY PASTE THIS, OPEN THE FILE WITHIN DataStore3/server)
```py
{
    "ipfilter": false,             # Allow only Roblox IPs through (Disable when running in-studio)
    "hostname": "10.0.0.1",        # Private IP (Not localhost and not public ip)
    "port": 80,                    # Leave this as 80 unless you change your port forwarding rules
    "debug": true                  # Runs in debug mode, Disable in production
}
```
5. Create a database user by entering the following command
```bash
python CreateUser.py
```
6. Start your DataStore3 Service by entering the following command
```bash
python main.py
```
7. Head over to your dashboard, your URL should appear on the screen if not go to your browser and enter your private IP followed by the port you entered. Example 10.0.0.1:80
## Roblox
### Import Method
1. go to [https://www.roblox.com/library/7062622838](https://www.roblox.com/library/7062622838) and click on `Get`
2. In studio just import the model and move the content into `ServerScriptService`
3. Enter your details into `Script` which is within the `DataStore3` model
### Manual Method
1. [Copy](https://raw.githubusercontent.com/NotReeceHarris/DataStore3/main/roblox/DataStore3Library.lua) and Paste the library code within your `ServerScriptService` as a `ModuleScript` rename the ModuleScript to `DataStore3Libary`
2. Create a script file and copy paste the following.
```lua
local DataStore3 = require(game:GetService("ServerScriptService").DataStore3Libary);

local url = ""       -- Database hostname eg. (IPV4, URL) [DO NOT INCLUDE HTTP:// OR WWW.]
local apiKey = ""    -- Key used to access database
local username = ""  -- Database owner username (not roblox username)

local Players = game:GetService("Players")
```
Fill out the details needed above and continue to write your script below.