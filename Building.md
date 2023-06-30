> This page teaches you how to build Edak Engine. If you're looking to get a ready-to-download build, please check [releases](https://github.com/Skullbite/Edak-Engine/releases/).

## 1. Prerequisites 
- [Haxe (Latest)](https://haxe.org/download/)
- [Git](https://git-scm.com/)
- [XCode (Only required on Mac)](https://apps.apple.com/us/app/xcode/id497799835?mt=12)
- Individual Components: "MSVC v142 - VS 2019 C++ x64/x86 build tools" and "Windows SDK (10.0.17763.0)"
  - *Only required if you're compiling on Windows.*
  - Available in [Visual Studio Community 2019](https://visualstudio.microsoft.com/vs/older-downloads/).

## 2. Recommendations
- [Visual Studio Code](https://code.visualstudio.com/) (It's a really good code editor.)
  - [Haxe Extension Pack](https://marketplace.visualstudio.com/items?itemName=vshaxe.haxe-extension-pack)

## 3. Clone EE
First thing to do is get a copy of the Edak Engine source code. You can do this by running the following commands:
```
git clone https://github.com/Skullbite/Edak-Engine.git
cd Edak-Engine
```

## 4. Haxelib modules
Once you have your prerequisites installed, run the following commands in your terminal:
```
haxelib install flixel
haxelib install flixel-ui
haxelib install flixel-addons
haxelib install openfl
haxelib install lime
haxelib install hxcodec 2.6.1
haxelib install yaml
haxelib install hscript
haxelib install teascript
haxelib git discord_rpc https://github.com/Aidan63/linc_discord-rpc

haxelib run lime setup
```

## 5. Building
After everything is set up, run `lime build <windows/mac>` to start building your Edak Engine instance.

## Notes
- The first time you build the game, it could take 20-30 minutes or longer. This is because it has to build each and every module for the game to use, any builds after that will generally compile much faster as they only rebuild edited files.

- If you intend on maintaining a source code of EE on github or anywhere else, be sure to [change the remote origin url](https://stackoverflow.com/questions/2432764/how-do-i-change-the-uri-url-for-a-remote-git-repository) before making commits.