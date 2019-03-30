## This version is for desktop (only Linux for while). This part of documentation is important to obtain the truth desktop version.

To package the app I used the **electron-builder**. And in my view it's little obscure and little documented.
Because of that I will describe how to compile and how I made the packaging.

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

Below "devDependecies". After this, do the command `cd colorful-snake-game` on terminal or console and you need run the _cli.js_ of the electron-builder. In generally, in file structure the _cli.js_ is in: **node_modules => electron-builder => out => cli**.

So, run the _cli.js_ with his absolute path and a name, `/node_modules/electron-builder/out/cli/cli.js Snake`. I don't know yet the parameters of the _cli.js_, but with you should add an icon, description and other things in the package.json and command line in terminal. After run this line it will start the packaging. The _cli.js_ uses the _package.json_ information to make the packaging. As the "name" for an example, to change this, put "product" in the "build" to define the product name and change the name.

### An extra:

In my _package.json_ appears "electron-packager" and "electron-forge" too, because I made some tests before I got make the packaged version. 
And if you want make a packaged version for Windows or MacOs you should change "dist:linux" to "dist:windows" or mac, change the parts with "linux", change the "build" part and add different frameworks of _electron-builder_ as the **electron-winstaller** for Windows version. And I recommend that you read the orginal documentation [electron-builder-github](https://github.com/electron-userland/electron-builder)