The **Plugin API** allows you to use already existing functions for handling Discord messages without directly handling the Discord.js message object. The **Plugin API** is a external package which needs to be installed and required inside your plugin. 

## Install the Plugin API
To install it, change into your plugins directory and run `npm install cordlr-plugin --save`. This will install the cordlr-plugin package into your bot-plugin and allows access to multiple helper and database querying functions.

## Code example
```js
const CordlrPlugin = require('cordlr-plugin')

class MyPlugin extends CordlrPlugin {
  constructor (bot, config) {
    super(bot, config)

    // Bot meta data
  }

  myFunction (message, args, flags) {
    this.sendReply(message, 'My reply')
  }
}
```

## Documentation and further informations
Now you're ready to use the Plugin API. Read more about the Plugin API [here](https://github.com/Devcord/cordlr-plugin/tree/master/docs)