# Prerequisites
This plugin requires [Microsoft .NET Framework 4.6.2](https://dotnet.microsoft.com/download/dotnet-framework) or later.

Supported operating systems are Windows 8+. 

# Step 1: Setup Discord Bot
1. Go to the [Bot creation page](https://discordapp.com/developers/applications/me/create).

2. Enter the name of your bot in the "APP NAME" section

3. (Optional) If you'd like, add an App Description and an App Icon (Avatar)

4. Press the "Create App" button 

 ![Step 4](https://puu.sh/vr8DB/82a4f3644d.png)

5. Click "Create a Bot User"

 ![Step 5](https://puu.sh/vr8HH/14c0b52ccf.png)


# Step 2: Invite the Bot to your Server
1. In the "APP DETAILS" section, look for "CLIENT ID"

 ![Step 1](https://puu.sh/vr8WS/de88c97701.png)

2. Replace `CLIENT_ID_HERE` with your Client ID in the following link: ` https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID_HERE&scope=bot&permissions=8 `. For example, if your Client ID was `304822618350157836`, then your link should be ` https://discordapp.com/oauth2/authorize?client_id=304822618350157836&scope=bot&permissions=8 `

3. Open the link you created in previous step in your browser. Select a server to join from the list. You must have server-management privileges on the server, or else it will not show up on the list. If you do not have server-management privileges, give the link to an admin of the server and ask them to add it. If you get "Unknown Error", please make sure you created a bot user (see step 5 in "Setup Discord Bot"). Press "Authorize" to continue.

 ![Step 3](https://puu.sh/vr9ey/81bbf2476a.png)

4. Unless the option was unchecked, your Bot should have Administrator privileges. Please note that your Bot must be able to access all voice channels that you want it to be able to join. If your server admin does not want your Bot to have Administrator privileges, then please ask them to give the bot access to the desired voice channels. 


# Step 3: Plugin Setup
1. Download `ACT_DiscordTriggers.dll` from the [Releases](https://github.com/Makar8000/ACT-Discord-Triggers/releases) page.

2. Right click the `ACT_DiscordTriggers.dll` file, open "Properties" and [unblock](https://i.imgur.com/1jKkccl.png) the dll if necessary.

3. Place the `ACT_DiscordTriggers.dll` file in the `%APPDATA%\Roaming\Advanced Combat Tracker\Plugins\` folder.

4. Run Advanced Combat Tracker as Administrator.

5. Click the Plugins tab and press "Browse".

6. Open `ACT_DiscordTriggers.dll`.

7. Press "Add/Enable Plugin" in ACT.

8. Use the Up/Down arrows to move `ACT_DiscordTriggers.dll` to the top of the plugin list. This is so that the plugin is loaded first. Note: if you are using ngld's overlayplugin, then discord triggers should be loaded after (below) that.

9. Restart ACT.

10. Click on the newly created "Discord Triggers" tab.


# Step 4: Grabbing your Bot Token
1. Go to the [Bot management page](https://discordapp.com/developers/applications/me) and select your Bot. 

2. Under "App Bot User" there should be a field for "Token". Click "click to reveal" and copy this Token.

 ![Step 2](https://puu.sh/vragr/c3e9332672.png)

3. Put the Token that you copied in the "Discord Bot Token" section of the Plugin. Do not share this token with others.

 ![Step 3](https://puu.sh/vsj5y/d43fbdd787.png)

4. Restart ACT and you are finished!

# Using the Bot

If all is setup correctly (and I didn't break something), the discord bot will go online every time you start ACT. Select a server and channel from the drop-down boxes and press "Join Channel" to make the bot join that channel. The token and ID you entered will save when you close ACT so you do not have to enter that again.

# Known Issues

Please see the [issues](https://github.com/Makar8000/ACT-Discord-Triggers/issues) page for a list of known bugs.

# Help!

Please see the [Common Questions and Issues](https://github.com/Makar8000/ACT-Discord-Triggers/wiki/Common-Questions-&-Issues) page.