## General

`wal-discord` will read `$HOME/.config/wal-discord/master.scss`, the main scss file used to generate the final css file.

`master.scss` imports `$HOME/.config/wal-discord/backend.scss`, which is a symlink to the default backend, used if no other backend is specified via command line options.

`backend.scss` defines the 5 colors needed by `master.scss`. More about this in [Backends](https://github.com/guglicap/wal-discord/wiki/backends).

The resulting css file is located by default at `$HOME/.cache/wal-discord/style.css`.

## Command-line options

| Option | Functionality |
| ------ | ------------- |
| -h | Show usage |
| -s | Output to stdout |
| -o \<filename\> | Output to $filename |
| -b \<backend\> | Use $backend instead of default backend |
| -u | force update of config files |
| -t | generate BetterDiscord theme |
| -x | generate Firefox theme |

## Using with BeautifulDiscord

Assuming you performed the setup steps described in [Installation](https://github.com/guglicap/wal-discord/wiki/Installation#set-up-with-beautifuldiscord) Discord should automatically reflect changes, thus all you need to do is run `wal-discord [-b backend]`

## Using with BetterDiscord

The `-t` flag will do the following: 
* prepend the generated css file with an header, this is needed for BetterDiscord to recognize this file as a theme
* if `-o file` or `-s` were not specified, set `${HOME}/.config/BetterDiscord/themes/wal_discord.theme.css` as the output file, as long as `${HOME}/.config/BetterDiscord/themes/` exists.

Thus, if you run `wal-discord -t [-b backend]`, you should end up with a BetterDiscord theme.  
Unfortunately, BetterDiscord can't update themes on the fly, so every time you change something you need to reload Discord (with Ctrl-R, for example).