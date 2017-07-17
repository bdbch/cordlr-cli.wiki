This guide will teach you how to setup a new Cordlr Bot for your Discord server.

**Important Note**<br>
You can also use the **Yeoman generators** for [plugins](https://github.com/Devcord/generator-cordlr-plugin) or [servers](https://github.com/Devcord/generator-cordlr-server) to save time and energy.

## Create a Discord Bot Token and Client-ID

You can create a token and client-id at https://discordapp.com/developers/applications/me. You will have to login with your Discord credentials and this will provide you with the option to add a **New App**, here you have to make a name for your bot and optionally add description and avatar. When you are done click **Create App**. 

This will redirect you to a new page where you can see your bot details such as **Client-ID**, Client-Secret, Username and **Token**. 

Here you will be needing the **Client-ID** and **Token** which can be made visible by clicking on **click to reveal**. The Token will be used to start the bot and Client-ID will be used to invite the bot to your own server.

> This is your unique bot token, do **not** share with strangers!

## Creating the Bot Directory

1. Create a new folder on your system. You can name it what ever you want (E.g `mkdir myCordlrBot`).
2. Use a Terminal or CMD and change into your new folder (E.g `cd myCordlrBot`).
3. Run `npm init` to initialise a new NPM package.
4. Run `npm install cordlr-cli --save` to install Cordlr.

>(Bots can be handled as Packages OR Repositories too, just make sure to secure your repository and keep your bots token out of the public code)

## Adding the cordlr.json configuration file

In your new folder create a file called **cordlr.json**. This is the main configuration file which your bot will rely on and holds all the important information about plugins and the authentication token.

You can use the following demo code for this file. (remove // comments)

```js
{
  "token": "put-your-super-secret-bot-token-here",
  "prefix": "!",
  "plugins": [
    "cordlr-ddg",
    "cordlr-giphy",
    // add more plugins here
  ]
}
```
- **Token**: Your Discord Bot Token [Create a Discord Bot Token and Client-ID](#create-a-discord-bot-token-and-client-id).
- **Prefix**: The prefix to trigger a command (E.g `!help`).
- **Plugins**: A list of desired plugins. (**Note**: Plugins need to be installed before use - E.g `npm i -S cordlr-ddg`)

As you can see, there are two predefined plugins, they are not required and can be removed. You can add or remove as many plugins as you want. 
- **Add**: `npm install cordlr-ddg cordlr-giphy --save` or `yarn add cordlr-ddg cordlr-giphy`
- **Remove**: `npm uninstall cordlr-ddg cordlr-giphy --save` or `yarn remove cordlr-ddg cordlr-giphy`

## Invite the Bot to your server
Make sure you have created a server / guild on discord, then copy the URL into your browser and changed the Client-ID to your actual Client-ID you got from [Create a Discord Bot Token and Client-ID](#create-a-discord-bot-token-and-client-id).

`https://discordapp.com/api/oauth2/authorize?client_id=`**`Client-ID`**`&scope=bot&permissions=0`

For more information read the Discord oauth2 [documentation](https://discordapp.com/developers/docs/topics/oauth2).

## Starting the Bot

You can now start the bot with `node_modules/cordlr-cli/bin/cordlr start` or update the script section in your **package.json** file
```js
"scripts": {
  "start": "cordlr start"
  // "test": "echo \"Error: no test specified\" && exit 1"
},
```
and run `npm start` or `yarn start`.

## Core Plugin Command
- **!help**: Lists all available commands.
- **!plugins**: Lists all installed Cordlr plugins.
- **!stats**: Shows the server stats.
- **!users**: Shows the current user count.
- **!prune x**: Prunes (delete/remove/clean) the last x messages.
- **!restart**: Restarts the current bot instance.
- **!update**: Updates the current bot instance.
- **!stop**: Stops the current bot instance.