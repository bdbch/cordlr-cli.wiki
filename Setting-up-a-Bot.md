This guide will teach you how to setup a new Bot for your Discord server.

**Important Note**<br>
You can also use the Yeoman generators for [plugins](https://github.com/Devcord/generator-cordlr-plugin) or [servers](https://github.com/Devcord/generator-cordlr-server) to save time and energy.

## Register the Bot on Discord

You can register your bot at https://discordapp.com/developers/applications/me. On this page, click on **New App**. Add a name for your bot and fill out the other fields. Click on "Create App" to finish of the bot creation.

You will now see a new page with your bots data. Here you can find the hidden Token you can make visible by clicking on **click to reveal**. This token will allow your bot to login via Cordlr.

> Make sure to keep this token safe and don't send it over the internet.

## Creating the Bot Directory

1. Create a new folder on your system. You can name it what ever you want
1. Use a Terminal or CMD and change into your new folder
1. Run `npm init` to initialise a new NPM package

>(Bots can be handled as Packages OR Repositories too, just make sure to secure your repository and keep your bots token out of the public code)

## Adding the cordlr.json

In your new folder create a file called **cordlr.json**. This file is the main configuration your bot will rely on and holds all important informations about plugins and the authentification.

You can use the following demo code for this file.

```js
{
  "token":"[put your bot token here]",
  "prefix":"!",
  "plugins": [
    "cordlr-help2",
    "cordlr-giphy"
  ]
}
```

Now put your generated token from [Register the Bot on Discord](#register-the-bot-on-discord) into the placeholder to make your bot ready to start. As you can see, there are two plugins predefined. They are not required and can be taken out.

If you wish to use them anyway, you first need to install them into your bots directory. We're using NPM or Yarn for that. Simply run `npm install cordlr-help2 cordlr-giphy --save` to install the plugins into the **node_modules** folder. They will be loaded from there.

> Plugins can also be loaded from a folder called **plugins** in your bot directory (if you want to develop your own plugin OR want to install a plugin without any NPM repo)

## Starting the Bot

Thats it! You can run the bot now via running `cordlr start` in your new folder.