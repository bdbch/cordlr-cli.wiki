Installing plugins in Cordlr works via NPM or Yarn and can be done really quick.

## Searching for Cordlr Plugins

You can use [this link](https://www.npmjs.com/search?q=cordlr-) to search for Plugins while we setup our own plugin repository.

## Installing a plugin

If you found a plugin you want to install you can use the following methods:

###### Installing via NPM

`npm install cordlr-[plugin-name] --save`

###### Installing via Yarn

`yarn add cordlr-[plugin-name]`

## Adding a plugin to your configuration

Inside your bots **cordlr.json** add the plugin name to the array of **plugins**.

## Installing plugins manually

You can also install plugins via adding a plugin folder inside a `plugins` folder and add the folder name to your **cordlr.json**