> [Empty Dialogue Script](https://github.com/Skullbite/Edak-Engine/wiki/Template-Scripts#dialogue) - [Example Dialogue Script](https://github.com/Skullbite/Edak-Engine/tree/edak/assets/dialogue/senpai)

Dialogue scripts are used to make dialogue boxes.

## How to use
Dialogue scripts must be structured like this `dialogue/<boxname>/init.hx`. You can also place your box assets in the `<boxname>` folder.

## Variables
- `dia`: The current dialogue class, used to edit the dialogue box.
- `FlxSprite`
- `Paths`: A custom paths instance that only reads for images and atlases inside the `<boxname>` directory.
- `_Paths`: The global paths instance.
- `vars`: A map for persistent variable storage.

## Portraits
`dia.portraits` is a map for sprites that are used in dialogue.

You can set portraits by using `dia.portraits["namehere"] = new FlxSprite();` and setting sprite the sprite properties.

## Portrait Animations
There are a few animations you can add to your portrait sprites to make them move during dialogue.

- `pre`: Before the next dialogue line starts, this animation will play.
- `enter`: Whenever your portrait becomes visible, it will play once when the text starts.
- `talk`: While the dialogue is still being typed out, this animation will play.