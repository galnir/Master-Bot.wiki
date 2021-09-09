## Install Node
1. Go to [nodejs.org](NodeJS.org).
2. Download the current version(v16).
3. Follow the on-screen instructions to install.

## Installing Git
1. Go to [git-scm.com](https://git-scm.com)
2. Download the latest version.
3. Follow the on-screen instructions to install.

## Installing Python
1. Go to [python.org](https://python.org)
2. Download the latest version.
3. Follow the on-screen instructions to install.<br>
    a. _Make sure you select "add Python to PATH"_.<br>
    b. _Make sure you select "disable path file limit"_.

## Install NPM Modules
1. Open command prompt as administrator
2. Type `cd C:\Bots\master-bot` (or whatever the file path is for your bot)
3. Then type `npm install discord.js`
4. Then type `npm install ffmpeg`
5. Finally, type `npm i`

## Configuration file
1. Create a file in the bot's root directory called "config.json"
2. Then follow [this guide](https://github.com/galnir/Master-Bot/wiki/Creating-configuration-file) to see what you need to put in the file.
3. Come back to this guide once you have created and entered details into the config.json file.

## Inviting the bot
1. Go to `https://discord.com/api/oauth2/authorize?client_id=**BOT-ID-HERE**&permissions=0&scope=bot`
2. Make sure you replace `**BOT-ID-HERE**`, with your bot's actual id.
3. You can get your bot id from the Discord [Developer Portal](https://discord.com/developers/applications).
4. Once on that page, you will have to "authorize" the bot to join one of your servers.

## Starting your bot
1. Back to command prompt, make sure you are within the bot root directory.
2. You can do this by typing `cd C:\Bots\master-bot` (or whatever your file path is for your bot)
3. Type `node index.js`
4. The command prompt should then display `Ready!`, this means your bot should be online!
