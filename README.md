<p align="center"><img src="assets/toastie-320.png" alt="Toastie" width="150"></p>

# Toastie CLI

Makes mods for Toast Flipper.

[Download `toastie.exe`](../../releases/latest). It is one file for Windows, and
you do not need to install anything else.

## Commands

```
toastie create my-mod          start a new mod folder
toastie build                  pack it into dist\my-mod.tfm
toastie dev                    pack it and start the game
toastie install my-mod.tfm     copy a mod into Toastie
toastie config                 show or change settings
```

`toastie create` asks you nothing. It uses your git name for the author and makes
a title out of the folder name. You can pass `--title`, `--author`,
`--description` or `--dir` if you want something else.

`toastie build` with no arguments packs the folder you are in. If you are in a
folder with several mods inside `mods\`, it packs all of them. Output goes to
`dist\` unless you pass `--out`. If a script has a mistake, you get its file name
and the error before anything is packed.

`toastie dev` is the one to use while making a mod. It packs straight into
Toastie's `mods` folder and opens the game. Add `--no-launch` if you only want
to pack.

## Set it up once

Tell the CLI where things are:

```
toastie config set loaderDir "C:\Games\Toastie"
toastie config set gameExe "C:\Program Files (x86)\Steam\steamapps\common\Toast Flipper\Toast Flipper.exe"
```

`loaderDir` is the folder holding `Toastie.exe`. Settings are saved in
`%USERPROFILE%\.toastie.json`.

## Writing a mod

A mod is a folder with a `main.js` in it, an optional `src` folder for more
scripts, and an `assets` folder for images and sound. The first lines of
`main.js` describe the mod:

```js
// @name My Mod
// @author You
// @version 1.0.0
// @description What it does, in one line.
```

Then the script returns what the Mods screen should show, including a settings
page if you want one. The [mod docs](https://toastieloader.github.io/docs/mod-api.html)
cover the folder layout, settings and assets.

## Licence

The CLI is closed source, but free to use. You can share links to the official
releases. See [LICENSE](LICENSE).
