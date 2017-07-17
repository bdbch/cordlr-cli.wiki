This little guide will show you how to create a new plugin.

## Initialising your plugin

> We recommend to use the devserver inside the cordlr-cli repository since it allows you to debug it directly inside VS Code or run the server from the same repository

Create a new folder inside your servers `plugins` folder with your plugins name prefixed with a `cordlr-`

> Cordlr plugins are **always** prefixed with `cordlr-` so users can easily find them on npm

Inside your new plugin folder, run `npm init` and add all package informations for your plugin.

## Creating the entry point

Cordlr plugins are always starting inside the `index.js`. Create this file inside your plugins folder and add the following code to your index.js

```js
module.exports = class MyPluginName extends CordlrPlugin {
  constructor (bot, config) {
    this.bot = bot
    this.config = config

    this.name = 'My Plugin'
    this.description = 'This plugin does something'
  }
}
```

This class will be created on Cordlrs plugin loader.

## Adding commands to your plugin

Inside your plugin class you can add commands to your bot via `this.commands`.

```js
module.exports = class MyPluginName extends CordlrPlugin {
  constructor (bot, config) {
    this.bot = bot
    this.config = config

    this.name = 'My Plugin'
    this.description = 'This plugin does something'

    // Register your plugins commands which are useable inside the chat here
    this.commands = {
      'command': {
        'usage': '<argument1> <argument2>',
        'function': 'doSomething',
        'description': 'This command does something',
        'permissions': []
      }
    }
  }
}
```

## Adding the functionality behind your command

Now you can add a function which will be triggered whenever this command is run from the Discord server. The function needs to be called the same what you named it inside the commands objects `function` key.

```js
module.exports = class MyPluginName extends CordlrPlugin {
  constructor (bot, config) {
    this.bot = bot
    this.config = config

    this.name = 'My Plugin'
    this.description = 'This plugin does something'

    // Register your plugins commands which are useable inside the chat here
    this.commands = {
      'command': {
        'usage': '<argument1> <argument2>',
        'function': 'doSomething',
        'description': 'This command does something',
        'permissions': []
      }
    }
  }

  // This will print the message to the server console + reply "Hello World" to the message
  doSomething (message) {
    console.log(message)
    message.reply('Hello World')
  }
}
```