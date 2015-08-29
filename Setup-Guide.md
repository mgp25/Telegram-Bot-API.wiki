##Setup guide

### How to get the token?

Start a new conversation with [@BotFather](telegram.me/BotFather), use the `/newbot` command to create a new bot. The BotFather will ask you for a name and username, then generate an authorization token for your new bot. 

![botfather](https://camo.githubusercontent.com/373bbf9cdf82f7880a02b371ba7d7a2d273e8ade/687474703a2f2f692e696d6775722e636f6d2f70474f744f636a2e706e67)

The token is a string along the lines of `110201543:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw` that will be required to authorize the bot and send requests to the Bot API.

### Dependencies

- Requires `php >= 5.5`
- `cURL` ext. required

> Composer package available. 

```
$ composer require mgp25/telegram-bot-api
```