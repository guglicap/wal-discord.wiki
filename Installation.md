Clone the repo and symlink the wal-discord script to somewhere in your `$PATH`.

By default, wal-discord will copy the repo `config` folder to `$HOME/.config/wal-discord`.  
Symlinking `$HOME/.config/wal-discord/master.scss` and `$HOME/.config/wal-discord/backends` to the respective folders in the repo `config` folder will make it so that you can update `wal-discord` by updating the repository.

`wal-discord` strictly depends on `sassc` and `bash`.

However, it only generates a css file, and doesn't actually load it into Discord.  

For that, you can either use [BeautifulDiscord](https://github.com/leovoel/BeautifulDiscord) or [BetterDiscord](https://betterdiscord.net/home/).  

I believe it's also possible the theme the discord web-app using browsers addons, but I haven't looked into that yet.

## Set-up with BeautifulDiscord

Once you have BeautifulDiscord installed, simply run `wal-discord; beautifuldiscord --css $HOME/.cache/wal-discord/style.css`.

## Set-up with BetterDiscord

If you already have BetterDiscord setup, you're pretty much done, have a look at [Usage](https://github.com/guglicap/wal-discord/wiki/Usage#using-with-betterdiscord) for information on how to apply the theme.

