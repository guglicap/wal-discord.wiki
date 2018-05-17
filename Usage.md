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

## Tips

You can use `wal-discord -s | xclip -selection clipboard` to copy the css to the clipboard, in order to paste it into BetterDiscord custom css menu.

You can change the default backend by symlinking `$HOME/.config/wal-discord/backend-youwant.scss` to `$HOME/.config/wal-discord/backend.scss`

