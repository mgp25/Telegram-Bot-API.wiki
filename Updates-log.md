###October 28, 2015

- Most official clients support adding bots to channel administrators by now.

###October 8, 2015

- Added initial channel support for bots (no Telegram clients support this at the moment, please wait for updates):
- The Chat field in the [Message](https://core.telegram.org/bots/api#message) is now of the new type [Chat](https://core.telegram.org/bots/api#chat).
- You can now pass a channel username (in the format **@channelusername**) in the place of _chat_id_ in all methods (and instead of _from_chat_id_ in [forwardMessage](https://core.telegram.org/bots/api#forwardmessage)). For this to work, the bot must be an administrator in the channel (and that‘s exactly what Telegram clients don’t support yet — adding bots as administrators coming soon).


###September 18, 2015

- Bots can now download files and media sent by users.
- Added [getFile](https://core.telegram.org/bots/api#getfile) and [File](https://core.telegram.org/bots/api#file).

###September 7, 2015

- You can now send [JSON requests](https://core.telegram.org/bots/api#making-requests) (please note that this doesn't work for file uploads: use multipart/form-data to upload files).
- Added very basic [markdown support](https://core.telegram.org/bots/api#using-markdown). New field _parse_mode_ added to [sendMessage](https://core.telegram.org/bots/api#sendmessage). For the moment messages with markdown will be only displayed correctly in Telegram for Android. Other official apps will catch up soon. This will only work with messages from bots.

###August 29, 2015

- Added support for self-signed certificates: upload your _certificate_ using the certificate parameter in the [setWebhook](https://core.telegram.org/bots/api#setwebhook) method.
- You can now make [new requests](https://core.telegram.org/bots/api#making-requests-when-getting-updates) when responding to webhook updates.

###August 15, 2015

- Added new type [Voice](https://core.telegram.org/bots/api#voice) and new method [sendVoice](https://core.telegram.org/bots/api#sendvoice) for sending voice messages.
- Earlier [Audio](https://core.telegram.org/bots/api#audio) and [sendAudio](https://core.telegram.org/bots/api#sendaudio) should now be used for sending music files. Telegram clients will show such files in the in-app music player. If you were using [sendAudio](https://core.telegram.org/bots/api#sendaudio) for your bot to send voice messages, please use [sendVoice](https://core.telegram.org/bots/api#sendaudio) instead.
- Added optional fields _performer_, title to the [Audio](https://core.telegram.org/bots/api#audio) object and [sendAudio](sendAudio) method.
- Added optional field voice to the [Message](https://core.telegram.org/bots/api#message) object.

###July 2015

- The thumb field is now optional for [Video](https://core.telegram.org/bots/api#video), [Sticker](https://core.telegram.org/bots/api#sticker) and [Document](https://core.telegram.org/bots/api#document) objects
- The API now supports both video and photo captions. The **caption** field has been removed from the [Video](https://core.telegram.org/bots/api#video) object and added to the Message object instead.
- **caption** and **duration** optional fields have been added to the [sendVideo](https://core.telegram.org/bots/api#message) method.
- Fixed typo: **user_id** in the Contact object is now correctly labeled as Integer, not String

###June 24, 2015

- The bot platform was [officially launched](https://telegram.org/blog/bot-revolution).