Installing plugins for Cordlr works with NPM or Yarn.

## Searching for Cordlr Plugins

You can use [this link](https://www.npmjs.com/search?q=cordlr-) to search for Plugins while we setup our own plugin repository.

## Installing a plugin

If you have found a plugin you want to install you can use the following methods:

###### Install via NPM

`npm install cordlr-[plugin-name] --save`

###### Install via Yarn

`yarn add cordlr-[plugin-name]`

## Adding a plugin to your configuration

Inside your bots **cordlr.json** add the plugin name to the array of **plugins**.
```js
"plugins": [
  "cordlr-[plugin-name]"
]
```

## Installing plugins manually

You can also install plugins by adding a cordlr plugin inside a `plugins` folder and then add the plugin name to your **cordlr.json**

1. Create the *plugin* folder within your project folder - E.g `mkdir plugins`
2. Manually move your plugin to `/plugins/cordlr-[plugin-name]`
3. Then update **cordlr.json** file
```js
"plugins": [
  "cordlr-[plugin-name]"
]
```