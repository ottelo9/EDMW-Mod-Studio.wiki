- `.edmwmap` is the editable project format used by the Map Designer.
- `.rmv`, terrain data, and the native generator are internal contents of the map LAN export.
- `.edmwciv` is an editable civilization project; LAN exports carry its verified installation package.
- The designer reads the selected EDMW installation for source data. Workspace export installs on the sender, while remote installation requires recipient acceptance. Home tracks installed maps and civilization packages for sharing and uninstall; Home sharing does not reinstall them on the sender.

Map installation adds generated map files without replacing the game's original maps or DLLs. Civilization packages modify supported game data and model targets with tracked backups and uninstall.

## Build and compatibility

See [the project README](https://github.com/ottelo9/EDMW-Mod-Studio/blob/main/README.md) for source builds and [development](https://github.com/ottelo9/EDMW-Mod-Studio/blob/main/docs/development.md#game-compatibility) for game compatibility details. Unsupported authored changes are blocked from export. See [credits](https://github.com/ottelo9/EDMW-Mod-Studio/blob/main/docs/credits.md) for geographic source notices.
