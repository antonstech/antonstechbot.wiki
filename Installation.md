# Here you will learn everything about how to install the bot
## Linux
### Debian based distro
- sudo apt-get git
- git clone https://github.com/antonstech/simplediscordbot                                                                                              
- cd antonstechbot
- sh setup.sh
### Fedora 
- sudo yum install python3-pip
- sudo yum install git 
- git clone https://github.com/antonstech/simplediscordbot                                                                                              
- cd antonstechbot
- pip3 install discord.py
- python3 start.py
### Arch Linux
- sudo pacman -S python3-pip
- sudo pacman -S git
- git clone https://github.com/antonstech/simplediscordbot                                                                                              
- cd antonstechbot
- pip3 install discord.py
- python3 start.py
## Windows
- Download [Python](https://www.python.org/ftp/python/3.9.2/python-3.9.2-amd64.exe)
- download [GIT ](https://github.com/git-for-windows/git/releases/download/v2.30.2.windows.1/Git-2.30.2-64-bit.exe)
- navigate via cmd to your desired installation folder
- run git clone https://github.com/antonstech/antonstechbot
- navigate to the folder
- execute `pip3 install discord.py
- execute `python3 start.py
# IMPORTANT: Get API tokens
To use the bot to its full extent you currently need 3 API Keys
The Discord Bot Token and the Riot Developer API Key
## Discord Bot Token
- go to [https://discord.com/developers](https://discord.com/developers)
- Unless you have an account with the developer portal, register first.
- Click on the menu icon and go to Applications. Then click on New Application. You will then be asked to enter a name for the app.
  name for the app.
- In the main Bot menu, create a Bot User by clicking the Add Bot button. The Public Bot button should be active so that others can invite your
  can invite your bot. The Requires OAuth2 Code Grant option, on the other hand, should be disabled.
- To invite the bot on your server, go to the main OAuth2 menu and check Scopes > Bot. With the generated link you can register the 
  Bot to the server. To do this, copy the link into the browser and select the appropriate server.
- The test server is quickly created. Use either the Discord website or the Discord app and click on the plus icon on the left side of the corresponding application.
## Riot Developer API Key
- go to [https://developer.riotgames.com](https://developer.riotgames.com) and register there
- copy the DEVELOPMENT API KEY and paste it at bot startup
## Osu Api Key
- go to [https://osu.ppy.sh/p/api/](https://osu.ppy.sh/p/api/) and log in with your Osu account or create one
- copy the api key and paste it at bot startup
## ipdata.co Api Key
- go to [https://dashboard.ipdata.co/sign-up.html](https://dashboard.ipdata.co/sign-up.html) and register there for free
- Copy the Api Key and paste it then

Translated with www.DeepL.com/Translator (free version)