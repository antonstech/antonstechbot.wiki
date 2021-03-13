# Hier erfährst du alles darüber wie du den Bot installierst
## Linux
### Debian basierte Distro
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
- Lade dir [Python](https://www.python.org/ftp/python/3.8.7/python-3.8.7-amd64.exe) herunter
- Lade dir [GIT ](https://github.com/git-for-windows/git/releases/download/v2.30.0.windows.1/Git-2.30.0-64-bit.exe) herunter
- navigiere über cmd in deinen Wunschinstallationsordner
- führe git clone https://github.com/antonstech/antonstechbot
- navigiere in den Ordner
- führe `pip3 install discord.py` aus
- führe `python3 start.py`aus
# WICHTIG: API Tokens bekommen
Um den Bot im vollen Umfang zu Nutzen benötigt man derzeit 2 API Keys
Den Discord Bot Token und den den Riot Developer API Key
## Discord Bot Token
- auf [https://discord.com/developers](https://discord.com/developers) gehen
- Sofern Sie noch keinen Account beim Developer-Portal besitzen, registrieren Sie sich zunächst.
- Klicken Sie auf das Menü-Symbol und wechseln Sie zu Applications. Danach klicken Sie auf New Application. Anschließend werden Sie danach gefragt, einen
  Namen für die App zu vergeben.
- Im Hauptmenü Bot erstellen Sie einen Bot User, indem Sie auf den Button Add Bot klicken. Der Schalter Public Bot sollte aktiv sein, damit andere Ihren
  Bot einladen können. Die Option Requires OAuth2 Code Grant sollte hingegen deaktiviert sein.
- Um den Bot auf Ihrem Server einzuladen, gehen Sie zum Hauptmenü OAuth2 und setzen ein Häkchen bei Scopes > Bot. Mit dem generierten Link können Sie den 
  Bot am Server anmelden. Dazu kopieren Sie den Link in den Browser und wählen den entsprechenden Server aus.
- Der Test-Server ist schnell erstellt. Benutzen Sie wahlweise die Discord-Webseite oder die Discord-App und klicken in der entsprechenden Anwendung links auf das Plus-Symbol.
## Riot Developer API Key
- gehe auf [https://developer.riotgames.com](https://developer.riotgames.com) und registriere dich dort
- kopiere den DEVELOPMENT API KEY und füge ihm beim Bot Start ein
## Osu Api Key
- gehe auf [https://osu.ppy.sh/p/api/](https://osu.ppy.sh/p/api/) und logge dich mit deinem Osu Account ein oder erstelle dir einen
- kopiere den Api Key und füge ihm beim Bot start ein
## ipdata.co Api Key
- gehe auf [https://dashboard.ipdata.co/sign-up.html](https://dashboard.ipdata.co/sign-up.html) und registriere dich dort kostenlos
- Kopiere den Api Key und füge ihn dann ein