This little guide will show you how to create a new plugin.

## Initialising your plugin

> We recommend you to use the **devserver** inside the cordlr-cli repository. It works great with Visual Studio Code Debugger since it allows you to debug directly inside VS Code. Without VS Code you can `cd` into the `devserver` folder and run `npm start` or `yarn start` or `../bin/cordlr start`.

While developing a new plugin you can use the `plugins` folder within the *devserver*, just make sure you prefix your plugin-folder name with `cordlr-`. (E.g `devserver/plugins/cordlr-[plugin-name]`). Then run `npm init` inside your *cordlr-[plugin-name]* to initiate a new npm project.

> Cordlr plugins are **always** prefixed with `cordlr-` so users can easily find them on npm

## Creating the entry point

Cordlr plugins always use `index.js` as entrypoint so create this file inside your *cordlr-[plugin-name]* folder and add the following code to your **index.js**

```js
module.exports = class MyPluginName extends CordlrPlugin {
  constructor (bot, config) {
    this.bot = bot
    this.config = config

    this.name = 'My Plugin' // The name that will be shown when using the core-plugin command "!plugins".
    this.description = 'This plugin does something' // The description that will be shown when using the core-plugin command "!plugins".
  }
}
```
This class will be created on Cordlr's plugin loader.

## Adding commands to your plugin

Inside your plugin class you can add commands to your bot via `this.commands`.

```js
module.exports = class MyPluginName extends CordlrPlugin {
  constructor (bot, config) {
    this.bot = bot
    this.config = config

    this.name = 'My Plugin'
    this.description = 'This plugin does something'

    this.commands = {
      'command': { // Name of your command (in this example the trigger will be !command).
        'usage': '<argument1> <argument2>', // Short usage explanation.
        'function': 'doSomething', // Name of the function that will be triggered by "!command".
        'description': 'This command does something', // Short description of what this command does.
        'permissions': [] // Will check whether the user has permission to execute this command.
      },
      // You can have multiple commands 
      // 'play': {
        // 'usage': '<arg1> <arg2>',
        // 'function': 'doSomethingElse',
        // 'description': 'This command does something else',
        // 'permissions': ['ADMINISTRATOR']
      // }
    }
  }
}
```
Read more about **permissions** [here](https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS)

## Adding the functionality behind your command

Now you can add a function which will be triggered whenever this command is run from the Discord server. The function needs to be called the same what you named it inside the commands objects `function` key.

```js
module.exports = class MyPluginName extends CordlrPlugin {
  constructor (bot, config) {
    this.bot = bot
    this.config = config

    this.name = 'My Plugin'
    this.description = 'This plugin does something'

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