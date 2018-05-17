Clone the repo and symlink `wal-discord` to somewhere in your `PATH`.

`wal-discord` strictly depends on `sassc`, `sed` and `bash`.

However, it only generates a css file, and doesn't actually load it into Discord.  

For that, you can either use [BeautifulDiscord](https://github.com/leovoel/BeautifulDiscord) or [BetterDiscord](https://betterdiscord.net/home/).  

I believe it's also possible the theme the discord web-app using browsers addons, but I haven't looked into that yet.

## Set-up with BeautifulDiscord

Once you have BeautifulDiscord installed, simply run `wal-discord; beautifuldiscord --css $HOME/.cache/wal-discord/style.css`.

## Set-up with BetterDiscord

Once you have BetterDiscord setup, you can use its Custom CSS menu to copy-paste the generated css.  
One very simple way to do it is to run `wal-discord -s | xclip -selection clipboard` to copy the css to the clipboard.

