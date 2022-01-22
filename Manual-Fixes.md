If you want to use Blitz's original version then you will likely need to use the following fixes:
### Java 16
Add `--add-opens java.desktop/java.awt=ALL-UNNAMED` to the start of your server's java arguments.
### Skript 2.6+
Add [this plugin](https://github.com/TPGamesNL/RuntimeSkriptAddonPatcher/releases/download/v1.0/SkriptAddonPatcher-PR.jar) into your plugins folder.