# **Welcome to the Telegram Bot API wiki!**
![wiki](http://cl.ly/image/2x0Y180Q3A43/1437006668.jpg)
--

## Quick Navigation

| **Telegram F.A.Q.** | **Setup Guide** | **Telegram Bot API** | **Telegram Bot updates** |
| ------------- | ------------- | ------------- | ------------- |
| ![legal](https://github.com/snowplow/snowplow/wiki/images/help.png)| ![setup](https://github.com/snowplow/snowplow/wiki/images/tools.png) | ![technical](https://github.com/snowplow/snowplow/wiki/images/database.png) | ![commit](https://github.com/snowplow/snowplow/wiki/images/users.png)
|  [Telegram F.A.Q.](https://telegram.org/faq)  | [Dependencies](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#dependencies) | [Technical info.](https://core.telegram.org/bots/api) |[Updates log](https://github.com/mgp25/Chat-API/wiki/WhatsApp-incoming-updates) |
| Provides answers to basic questions about Telegram. | All the things you need to make Telegram Bot API working | Ttechnical documentation about Telegram Bot API. | Telegram Bot API updates

* [How to get the token?](https://github.com/mgp25/Telegram-Bot-API/wiki#how-to-get-the-token)
* [Constructor](https://github.com/mgp25/Telegram-Bot-API/wiki#constructor)
* [getMe](https://github.com/mgp25/Telegram-Bot-API/wiki#getme---test-your-bot)
* [sendMessage](https://github.com/mgp25/Telegram-Bot-API/wiki#send-a-message)
* [forwardMessage](https://github.com/mgp25/Telegram-Bot-API/wiki#forward-a-message)
* [sendPhoto](https://github.com/mgp25/Telegram-Bot-API/wiki#send-a-photo)
* [sendChatAction](https://github.com/mgp25/Telegram-Bot-API/wiki#send-a-chat-action)
* [getUserProfilePhotos](https://github.com/mgp25/Telegram-Bot-API/wiki#get-user-profile-photos)
* [getUpdates](https://github.com/mgp25/Telegram-Bot-API/wiki#getupdates)
* [setwebhook](https://github.com/mgp25/Telegram-Bot-API/wiki#set-webhook)
* [getWebhookUpdates](https://github.com/mgp25/Telegram-Bot-API/wiki#get-updates-from-webhook)
* [ReplyKeyboardMarkup](https://github.com/mgp25/Telegram-Bot-API/wiki#replykeyboardmarkup)
* [ReplyKeyboardHide](https://github.com/mgp25/Telegram-Bot-API/wiki#replykeyboardhide)
* [ForceReply](https://github.com/mgp25/Telegram-Bot-API/wiki#forcereply)

### How to get the token?

Start a new conversation with [@BotFather](telegram.me/BotFather), use the `/newbot` command to create a new bot. The BotFather will ask you for a name and username, then generate an authorization token for your new bot. 

![botfather](https://camo.githubusercontent.com/373bbf9cdf82f7880a02b371ba7d7a2d273e8ade/687474703a2f2f692e696d6775722e636f6d2f70474f744f636a2e706e67)

The token is a string along the lines of `110201543:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw` that will be required to authorize the bot and send requests to the Bot API.

### Constructor

```php
$tg = new TelegramBot($token);
```

### getMe - Test your bot

A simple method for testing your bot's auth token.
Returns basic information about the bot in form of a User object.

- [getMe](https://core.telegram.org/bots/api#getme)

```php
$tg->getMe();
```

### Send a Message

Use this method to send text messages. On success, the sent Message is returned.

- [sendMessage](https://core.telegram.org/bots/api#sendmessage)

```php
$tg->sendMessage($chat_id, $text);
```
### Forward a Message

Use this method to forward messages of any kind. On success, the sent Message is returned.

- [forwardMessage](https://core.telegram.org/bots/api#forwardmessage)

```php
$tg->forwardMessage($chat_id, $from_chat_id, $message_id);
```

### Send a Photo

Use this method to send photos. On success, the sent Message is returned.

Supported image types: jpg, jpeg, png, gif, bmp and tif

- [sendPhoto](https://core.telegram.org/bots/api#sendphoto)

```php
$tg->sendPhoto($chat_id, $image, $caption);
```

### Send a Chat Action

Use this method when you need to tell the user that something is happening on the bot's side. The status is set for 5 seconds or less (when a message arrives from your bot, Telegram clients clear its typing status).

> Type of action to broadcast. Choose one, depending on what the user is about to receive: typing for text messages, upload_photo for photos, record_video or upload_video for videos, record_audio or upload_audio for audio  files, upload_document for general files, find_location for location data.

- [sendChatAction](https://core.telegram.org/bots/api#sendchataction)

```php
$tg->sendChatAction($chat_id, $action);
```

### Get User Profile Photos

Use this method to get a list of profile pictures for a user. Returns a UserProfilePhotos object.

- [getUserProfilePhotos](https://core.telegram.org/bots/api#getuserprofilephotos)

```php
$tg->getUserProfilePhotos($user_id);
```

### Get Updates

Use this method to receive incoming updates using long polling (Use this method to receive incoming updates using long polling (wiki)). An Array of Update objects is returned.
- [getUpdates](https://core.telegram.org/bots/api#getupdates)

```php
$tg->getUpdates();
```

The library supports all the methods listed on Bot API docs [page](https://core.telegram.org/bots/api#available-methods). More examples coming soon.

### Webhook

#### Set Webhook

Use this method to specify a url and receive incoming updates via an outgoing webhook. Whenever there is an update for the bot, we will send an HTTPS POST request to the specified url, containing a JSON-serialized Update. In case of an unsuccessful request, we will give up after a reasonable amount of attempts.

If you'd like to make sure that the Webhook request comes from Telegram, we recommend using a secret path in the URL, e.g. www.example.com/<token>. Since nobody else knows your bot‘s token, you can be pretty sure it’s us.

- [setWebhook](https://core.telegram.org/bots/api#setwebhook)

```php
$tg->setWebhook($url);
```

#### Get Updates from Webhook

When you set your webhook URL, Telegram will start sending POST requests whenever there's any incoming message/update with your bot. 
Below function will help you retrieve the updates. Returns an `Update` object.

```php
$tg->getWebhookUpdates();
```

### Use Custom Keyboard

#### ReplyKeyboardMarkup

This object represents a custom keyboard with reply options.

- [ReplyKeyboardMarkup](https://core.telegram.org/bots/api#replykeyboardmarkup)

Example:

```php
$customKeyboard = [
    ['7', '8', '9'],
    ['4', '5', '6'],
    ['1', '2', '3'],
         ['0']
];

$reply_markup = $tg->replyKeyboardMarkup($customKeyboard, true, true);
$tg->sendMessage($chat_id, $text, false, null, $reply_markup);
```

#### ReplyKeyboardHide

Upon receiving a message with this object, Telegram clients will hide the current custom keyboard and display the default letter-keyboard. By default, custom keyboards are displayed until a new keyboard is sent by a bot. An exception is made for one-time keyboards that are hidden immediately after the user presses a button

- [ReplyKeyboardHide](https://core.telegram.org/bots/api#replykeyboardhide)

`$selective`: Use this parameter if you want to hide keyboard for specific users only. Targets: 1) users that are @mentioned in the text of the Message object; 2) if the bot's message is a reply (has reply_to_message_id), sender of the original message.

```php
$reply_markup = $tg->replyKeyboardHide();
$tg->sendMessage($chat_id, $text, false, null, $reply_markup);
```

#### ForceReply

Upon receiving a message with this object, Telegram clients will display a reply interface to the user (act as if the user has selected the bot‘s message and tapped ’Reply'). This can be extremely useful if you want to create user-friendly step-by-step interfaces without having to sacrifice privacy mode.

- [ForceReply](https://core.telegram.org/bots/api#forcereply)

`$selective`: Use this parameter if you want to force reply from specific users only. Targets: 1) users that are @mentioned in the text of the Message object; 2) if the bot's message is a reply (has reply_to_message_id), sender of the original message.

```php
$reply_markup = $tg->forceReply();
$tg->sendMessage($chat_id, $text, false, null, $reply_markup);
```