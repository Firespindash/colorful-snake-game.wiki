## This version is for desktop (only Linux for while). This part of documentation is important to obtain the truth desktop version.

I just copied the code in the web version and paste in this version. 
But some modifications were made in this version. 

To package the app I used the **electron-builder**. And in my view it's little obscure and little documented.
Because of that I will describe how to compile and how I made the packaging.

To make this I used the frameworks: _electron-builder_, _electron-builder-lib_ and _electron-installer-appimage_.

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

Below "devDependecies". After this, do the command `cd colorful-snake-game` on terminal or console and run the _cli.js_ of the electron-builder. In generally, in file structure the _cli.js_ is in: **node_modules => electron-builder => out => cli**.