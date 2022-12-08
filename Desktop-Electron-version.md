## This is the desktop version. How to obtain the true desktop version.

WARNING: It may not work anymore, mainly because of its dependencies.
To package the app I used the **electron-builder**. And in my view it's a little obscure and poorly documented.
Because of that I will describe how I compiled it and how I made the packaging.

To make this I used the frameworks: _electron_, _electron-builder_, _electron-builder-lib_ and _electron-installer-appimage_.

First I added some things in the _package.json_. 

`"dist:linux": "electron-builder --linux AppImage"` 

To the "scripts" part. And:

`"build": {
    "appId": "com.firespindash.app",
    "linux": {
      "target": [
        "AppImage"
      ],
      "category": "Game"
    }` 

Below "devDependecies". After this, do the command `cd colorful-snake-game` on terminal or console and run the _cli.js_ from the electron-builder. In general, in file structure the _cli.js_ is in **node_modules => electron-builder => out => cli**.

So, run the _cli.js_ with his absolute path and a name, `/node_modules/electron-builder/out/cli/cli.js Snake`. I don't know why you need to add a name when running _cli.js_. And you should also add an icon, description and other things in the package.json in order for everything to work properly. After this, it will start the packaging. The _cli.js_ uses the _package.json_ information to make the packaging. To change this name thing, put "product" in the "build" to define the product name and change the name there.

### Extra info:

In my _package.json_ appears "electron-packager" and "electron-forge" too, because I made some tests before I made the packaged version. 
And if you want to make a packaged version for Windows or MacOs you just need to change "dist:linux" to "dist:windows" or "dist:macos", the parts with "linux", the "build" part and use a different framework from _electron-builder_, use the **electron-winstaller** for the Windows version, for example. And I recommend that you see the original documentation of [electron-builder-github](https://github.com/electron-userland/electron-builder).