This is a list of all the commands available in Puppeteer, along with detailed descriptions of what they do. The default prefix for commands is `!rp`, so to use a command `cmd`, one would type `rp!cmd`. For the sake of brevity, and due to the fact that this prefix can be changed, prefixes are omitted on this page.

# BASIC COMMANDS
## find
Usage: `find <query>`

Get a list of puppets whose description or name match the given query.

Aliases: `search`
## info 
Usage: `info <puppet>`

Show detailed info about the puppet specified.
## list
Usage: `list [user] [-Gg] [group(s)]`

Get a list of all of the puppets the specified user (default: self) has. If the `-g` flag is enabled, shows only puppets in the specified group(s). If the `-G` flag is enabled, shows all puppets except those in the specified group(s).

Aliases: `ls`
## new 
Usage: `new <username> [shortID] <trigger>`

Create a new puppet with the specified username and trigger pattern. If a shortID is specified, assign it to the new puppet.

Aliases: `create`, `register`, `init`
## remove
Usage: `remove <puppet(s)|*>`

Deletes the specified puppet(s). Asterisk `*` deletes all puppets after confirmation.

Aliases: `delete`, `del`, `rm`
# CONTROL COMMANDS
## msgrm
Usage: `msgrm [-f] [messageID(s)|range(s)]`

Deletes specified puppet message(s) (default: last sent). If the user is a moderator, asks for confirmation on every message sent by others before deleting, unless the `-f` flag is enabled.

Aliases: `msgdel`, `delmsg`
## toggle
Usage: `toggle [-a] [puppet]`

If a puppet is specified, proxies all of the user's messages using the specified puppet's profile in the current channel, or all channels if the `-a` flag is enabled. If no puppet is specified, resets behavior so that only messages with triggers will be proxied.
## whois
Usage: `whois [messageID()]`

Identify who posted the specified puppet message. (default: last posted)