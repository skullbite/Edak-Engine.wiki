> [Empty Character Script](https://github.com/Skullbite/Edak-Engine/wiki/Template-Scripts#character) - [Example Character Script](https://github.com/Skullbite/Edak-Engine/tree/edak/assets/characters/bf)

Character scripts are of course used to generate character sprites.

## How to use
Character scripts must structured like this `assets/<charactername>/init.hx`, you can also place your character assets in  the `<charactername>` folder.

## Variables
- `char`: The current character class, used to edit character data.
- `Paths`: A custom paths instance that only reads for images and atlases inside the `<charactername>` directory.
- `_Paths`: The global paths instance.
- `vars`: A map for persistent variable storage.