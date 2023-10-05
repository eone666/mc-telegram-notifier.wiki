Create new bot in BotFather and add it to your channel

## Commands:

### Minecraft:

- /setup - start setup the plugin
- /cancelsetup - cancel setup
- /config - edit config without editing config.yml manually

### Telegram:

- /setup - setup Telegram channel

## Config keys:

| Key                          | Description                                                                   | Type    |
|------------------------------|-------------------------------------------------------------------------------|---------|
| notifications.playerJoin     | enable/disable notification when player join                                  | boolean |
| notifications.playerQuit     | enable/disable notification when player quit                                  | boolean |
| notifications.prefix.enabled | enable/disable notification prefix                                            | boolean |
| notifications.prefix.text    | notification prefix text                                                      | string  |
| notifications.silentMode     | enable/disable silent mod                                                     | boolean |
| playerList.enabled           | enable/disable player list in pinned message                                  | boolean |
| playerList.messageId         | message id for player list (Only 0 is accepted as reset value)                | number  |
| playerList.header.enabled    | enable/disable header in player list                                          | boolean |
| playerList.header.text       | text for player list header                                                   | string  |
| playerList.footer.enabled    | enable/disable foter in player list                                           | boolean |
| playerList.footer.text       | text for player list footer                                                   | string  |