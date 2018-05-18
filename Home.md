**wal-discord** is a shell script which generates css files for Discord based on pywal themes.

It only supports pywal dark themes (and Discord dark theme) and is known not to work very well by default with some pywal integrated themes, such as gruvbox. That is because the main scss file from which the final resulting css file is generated expects colors to be gradiations of the same base color. However, a custom backend for such themes can easily be created. More about it in [Backends](https://github.com/guglicap/wal-discord/wiki/backends)
