### [](#available-types)Available types

All types used in the Bot API responses are represented as JSON-objects.

*   <a href="#user">User</a>
*   [GroupChat](#groupchat)
*   <a href="#message">Message</a>
*   <a href="#photosize">PhotoSize</a>
*   <a href="#audio">Audio</a>
*   <a href="#document">Document</a>
*   <a href="#sticker">Sticker</a>
*   <a href="#video">Video</a>
*   <a href="#voice">Voice</a>
*   <a href="#contact">Contact</a>
*   <a href="#location">Location</a>
*   [Update](#update)
*   [InputFile](#inputfile)
*   [UserProfilePhotos](#userprofilephotos)
*   [File](#file)
*   [ReplyKeyboardMarkup](#replykeyboardmarkup)
*   [ReplyKeyboardHide](#replykeyboardhide)
*   [ForceReply](#forcereply)

It is safe to use 32-bit signed integers for storing all <b>Integer</b> fields unless otherwise noted.

> <b>Optional</b> fields may be not returned when irrelevant.

#### [](#user)User

This object represents a Telegram user or bot.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>id</td>

<td>Integer</td>

<td>Unique identifier for this user or bot</td>

</tr>

<tr>

<td>first_name</td>

<td>String</td>

<td>User‘s or bot’s first name</td>

</tr>

<tr>

<td>last_name</td>

<td>String</td>

<td><i>Optional</i>. User‘s or bot’s last name</td>

</tr>

<tr>

<td>username</td>

<td>String</td>

<td><i>Optional</i>. User‘s or bot’s username</td>

</tr>

</tbody>

</table>

#### [](#groupchat)GroupChat

This object represents a group chat.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>id</td>

<td>Integer</td>

<td>Unique identifier for this group chat</td>

</tr>

<tr>

<td>title</td>

<td>String</td>

<td>Group name</td>

</tr>

</tbody>

</table>

#### [](#message)Message

This object represents a message.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>message_id</td>

<td>Integer</td>

<td>Unique message identifier</td>

</tr>

<tr>

<td>from</td>

<td><a href="#user">User</a></td>

<td>Sender</td>

</tr>

<tr>

<td>date</td>

<td>Integer</td>

<td>Date the message was sent in Unix time</td>

</tr>

<tr>

<td>chat</td>

<td><a href="#user">User</a> or [GroupChat](#groupchat)</td>

<td>Conversation the message belongs to — user in case of a private message, GroupChat in case of a group</td>

</tr>

<tr>

<td>forward_from</td>

<td><a href="#user">User</a></td>

<td><i>Optional</i>. For forwarded messages, sender of the original message</td>

</tr>

<tr>

<td>forward_date</td>

<td>Integer</td>

<td><i>Optional</i>. For forwarded messages, date the original message was sent in Unix time</td>

</tr>

<tr>

<td>reply_to_message</td>

<td><a href="#message">Message</a></td>

<td><i>Optional</i>. For replies, the original message. Note that the Message object in this field will not contain further _reply_to_message_ fields even if it itself is a reply.</td>

</tr>

<tr>

<td>text</td>

<td>String</td>

<td><i>Optional</i>. For text messages, the actual UTF-8 text of the message</td>

</tr>

<tr>

<td>audio</td>

<td><a href="#audio">Audio</a></td>

<td><i>Optional</i>. Message is an audio file, information about the file</td>

</tr>

<tr>

<td>document</td>

<td><a href="#document">Document</a></td>

<td><i>Optional</i>. Message is a general file, information about the file</td>

</tr>

<tr>

<td>photo</td>

<td>Array of <a href="#photosize">PhotoSize</a></td>

<td><i>Optional</i>. Message is a photo, available sizes of the photo</td>

</tr>

<tr>

<td>sticker</td>

<td><a href="#sticker">Sticker</a></td>

<td><i>Optional</i>. Message is a sticker, information about the sticker</td>

</tr>

<tr>

<td>video</td>

<td><a href="#video">Video</a></td>

<td><i>Optional</i>. Message is a video, information about the video</td>

</tr>

<tr>

<td>voice</td>

<td><a href="#voice">Voice</a></td>

<td><i>Optional</i>. Message is a voice message, information about the file</td>

</tr>

<tr>

<td>caption</td>

<td>String</td>

<td><i>Optional</i>. Caption for the photo or video</td>

</tr>

<tr>

<td>contact</td>

<td><a href="#contact">Contact</a></td>

<td><i>Optional</i>. Message is a shared contact, information about the contact</td>

</tr>

<tr>

<td>location</td>

<td><a href="#location">Location</a></td>

<td><i>Optional</i>. Message is a shared location, information about the location</td>

</tr>

<tr>

<td>new_chat_participant</td>

<td><a href="#user">User</a></td>

<td><i>Optional</i>. A new member was added to the group, information about them (this member may be bot itself)</td>

</tr>

<tr>

<td>left_chat_participant</td>

<td><a href="#user">User</a></td>

<td><i>Optional</i>. A member was removed from the group, information about them (this member may be bot itself)</td>

</tr>

<tr>

<td>new_chat_title</td>

<td>String</td>

<td><i>Optional</i>. A group title was changed to this value</td>

</tr>

<tr>

<td>new_chat_photo</td>

<td>Array of <a href="#photosize">PhotoSize</a></td>

<td><i>Optional</i>. A group photo was change to this value</td>

</tr>

<tr>

<td>delete_chat_photo</td>

<td>True</td>

<td><i>Optional</i>. Informs that the group photo was deleted</td>

</tr>

<tr>

<td>group_chat_created</td>

<td>True</td>

<td><i>Optional</i>. Informs that the group has been created</td>

</tr>

</tbody>

</table>

#### [](#photosize)PhotoSize

This object represents one size of a photo or a [file](#document) / <a href="#sticker">Sticker</a> thumbnail.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>file_id</td>

<td>String</td>

<td>Unique identifier for this file</td>

</tr>

<tr>

<td>width</td>

<td>Integer</td>

<td>Photo width</td>

</tr>

<tr>

<td>height</td>

<td>Integer</td>

<td>Photo height</td>

</tr>

<tr>

<td>file_size</td>

<td>Integer</td>

<td><i>Optional</i>. File size</td>

</tr>

</tbody>

</table>

#### [](#audio)Audio

This object represents an audio file to be treated as music by the Telegram clients.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>file_id</td>

<td>String</td>

<td>Unique identifier for this file</td>

</tr>

<tr>

<td>duration</td>

<td>Integer</td>

<td>Duration of the audio in seconds as defined by sender</td>

</tr>

<tr>

<td>performer</td>

<td>String</td>

<td><i>Optional</i>. Performer of the audio as defined by sender or by audio tags</td>

</tr>

<tr>

<td>title</td>

<td>String</td>

<td><i>Optional</i>. Title of the audio as defined by sender or by audio tags</td>

</tr>

<tr>

<td>mime_type</td>

<td>String</td>

<td><i>Optional</i>. MIME type of the file as defined by sender</td>

</tr>

<tr>

<td>file_size</td>

<td>Integer</td>

<td><i>Optional</i>. File size</td>

</tr>

</tbody>

</table>

#### [](#document)Document

This object represents a general file (as opposed to [photos](#photosize), [voice messages](#voice) and [audio files](#audio)).

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>file_id</td>

<td>String</td>

<td>Unique file identifier</td>

</tr>

<tr>

<td>thumb</td>

<td><a href="#photosize">PhotoSize</a></td>

<td><i>Optional</i>. Document thumbnail as defined by sender</td>

</tr>

<tr>

<td>file_name</td>

<td>String</td>

<td><i>Optional</i>. Original filename as defined by sender</td>

</tr>

<tr>

<td>mime_type</td>

<td>String</td>

<td><i>Optional</i>. MIME type of the file as defined by sender</td>

</tr>

<tr>

<td>file_size</td>

<td>Integer</td>

<td><i>Optional</i>. File size</td>

</tr>

</tbody>

</table>

#### [](#sticker)Sticker

This object represents a sticker.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>file_id</td>

<td>String</td>

<td>Unique identifier for this file</td>

</tr>

<tr>

<td>width</td>

<td>Integer</td>

<td>Sticker width</td>

</tr>

<tr>

<td>height</td>

<td>Integer</td>

<td>Sticker height</td>

</tr>

<tr>

<td>thumb</td>

<td><a href="#photosize">PhotoSize</a></td>

<td><i>Optional</i>. Sticker thumbnail in .webp or .jpg format</td>

</tr>

<tr>

<td>file_size</td>

<td>Integer</td>

<td><i>Optional</i>. File size</td>

</tr>

</tbody>

</table>

#### [](#video)Video

This object represents a video file.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>file_id</td>

<td>String</td>

<td>Unique identifier for this file</td>

</tr>

<tr>

<td>width</td>

<td>Integer</td>

<td>Video width as defined by sender</td>

</tr>

<tr>

<td>height</td>

<td>Integer</td>

<td>Video height as defined by sender</td>

</tr>

<tr>

<td>duration</td>

<td>Integer</td>

<td>Duration of the video in seconds as defined by sender</td>

</tr>

<tr>

<td>thumb</td>

<td><a href="#photosize">PhotoSize</a></td>

<td><i>Optional</i>. Video thumbnail</td>

</tr>

<tr>

<td>mime_type</td>

<td>String</td>

<td><i>Optional</i>. Mime type of a file as defined by sender</td>

</tr>

<tr>

<td>file_size</td>

<td>Integer</td>

<td><i>Optional</i>. File size</td>

</tr>

</tbody>

</table>

#### [](#voice)Voice

This object represents a voice note.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>file_id</td>

<td>String</td>

<td>Unique identifier for this file</td>

</tr>

<tr>

<td>duration</td>

<td>Integer</td>

<td>Duration of the audio in seconds as defined by sender</td>

</tr>

<tr>

<td>mime_type</td>

<td>String</td>

<td><i>Optional</i>. MIME type of the file as defined by sender</td>

</tr>

<tr>

<td>file_size</td>

<td>Integer</td>

<td><i>Optional</i>. File size</td>

</tr>

</tbody>

</table>

#### [](#contact)Contact

This object represents a phone contact.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>phone_number</td>

<td>String</td>

<td>Contact's phone number</td>

</tr>

<tr>

<td>first_name</td>

<td>String</td>

<td>Contact's first name</td>

</tr>

<tr>

<td>last_name</td>

<td>String</td>

<td><i>Optional</i>. Contact's last name</td>

</tr>

<tr>

<td>user_id</td>

<td>Integer</td>

<td><i>Optional</i>. Contact's user identifier in Telegram</td>

</tr>

</tbody>

</table>

#### [](#location)Location

This object represents a point on the map.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>longitude</td>

<td>Float</td>

<td>Longitude as defined by sender</td>

</tr>

<tr>

<td>latitude</td>

<td>Float</td>

<td>Latitude as defined by sender</td>

</tr>

</tbody>

</table>

#### [](#userprofilephotos)UserProfilePhotos

This object represent a user's profile pictures.

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>total_count</td>

<td>Integer</td>

<td>Total number of profile pictures the target user has</td>

</tr>

<tr>

<td>photos</td>

<td>Array of Array of <a href="#photosize">PhotoSize</a></td>

<td>Requested profile pictures (in up to 4 sizes each)</td>

</tr>

</tbody>

</table>

#### [](#file)File

This object represents a file ready to be downloaded. The file can be downloaded via the link `https://api.telegram.org/file/bot<token>/<file_path>`. It is guaranteed that the link will be valid for at least 1 hour. When the link expires, a new one can be requested by calling [getFile](#getfile).

> Maximum file size to download is 200MB

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>file_id</td>

<td>String</td>

<td>Unique identifier for this file</td>

</tr>

<tr>

<td>file_size</td>

<td>Integer</td>

<td><i>Optional</i>. File size, if known</td>

</tr>

<tr>

<td>file_path</td>

<td>String</td>

<td><i>Optional</i>. File path. Use `https://api.telegram.org/file/bot<token>/<file_path>` to get the file.</td>

</tr>

</tbody>

</table>

#### [](#replykeyboardmarkup)ReplyKeyboardMarkup

This object represents a [custom keyboard](https://core.telegram.org/bots#keyboards) with reply options (see [Introduction to bots](https://core.telegram.org/bots#keyboards) for details and examples).

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>keyboard</td>

<td>Array of Array of String</td>

<td>Array of button rows, each represented by an Array of Strings</td>

</tr>

<tr>

<td>resize_keyboard</td>

<td>Boolean</td>

<td><i>Optional</i>. Requests clients to resize the keyboard vertically for optimal fit (e.g., make the keyboard smaller if there are just two rows of buttons). Defaults to _false_, in which case the custom keyboard is always of the same height as the app's standard keyboard.</td>

</tr>

<tr>

<td>one_time_keyboard</td>

<td>Boolean</td>

<td><i>Optional</i>. Requests clients to hide the keyboard as soon as it's been used. Defaults to _false_.</td>

</tr>

<tr>

<td>selective</td>

<td>Boolean</td>

<td><i>Optional</i>. Use this parameter if you want to show the keyboard to specific users only. Targets: 1) users that are @mentioned in the _text_ of the <a href="#message">Message</a> object; 2) if the bot's message is a reply (has _reply_to_message_id_), sender of the original message.  

_Example:_ A user requests to change the bot‘s language, bot replies to the request with a keyboard to select the new language. Other users in the group don’t see the keyboard.</td>

</tr>

</tbody>

</table>

#### [](#replykeyboardhide)ReplyKeyboardHide

Upon receiving a message with this object, Telegram clients will hide the current custom keyboard and display the default letter-keyboard. By default, custom keyboards are displayed until a new keyboard is sent by a bot. An exception is made for one-time keyboards that are hidden immediately after the user presses a button (see [ReplyKeyboardMarkup](#replykeyboardmarkup)).

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>hide_keyboard</td>

<td>True</td>

<td>Requests clients to hide the custom keyboard</td>

</tr>

<tr>

<td>selective</td>

<td>Boolean</td>

<td><i>Optional</i>. Use this parameter if you want to hide keyboard for specific users only. Targets: 1) users that are @mentioned in the _text_ of the <a href="#message">Message</a> object; 2) if the bot's message is a reply (has _reply_to_message_id_), sender of the original message.  

_Example:_ A user votes in a poll, bot returns confirmation message in reply to the vote and hides keyboard for that user, while still showing the keyboard with poll options to users who haven't voted yet.</td>

</tr>

</tbody>

</table>

#### [](#forcereply)ForceReply

Upon receiving a message with this object, Telegram clients will display a reply interface to the user (act as if the user has selected the bot‘s message and tapped ’Reply'). This can be extremely useful if you want to create user-friendly step-by-step interfaces without having to sacrifice [privacy mode](/bots#privacy-mode).

<table class="table">

<tbody>

<tr>

<td><b>Field</b></td>

<td><b>Type</b></td>

<td><b>Description</b></td>

</tr>

<tr>

<td>force_reply</td>

<td>True</td>

<td>Shows reply interface to the user, as if they manually selected the bot‘s message and tapped ’Reply'</td>

</tr>

<tr>

<td>selective</td>

<td>Boolean</td>

<td><i>Optional</i>. Use this parameter if you want to force reply from specific users only. Targets: 1) users that are @mentioned in the _text_ of the <a href="#message">Message</a> object; 2) if the bot's message is a reply (has _reply_to_message_id_), sender of the original message.</td>

</tr>

</tbody>

</table>

> <b>Example:</b> A [poll bot](https://telegram.me/PollBot) for groups runs in privacy mode (only receives commands, replies to its messages and mentions). There could be two ways to create a new poll:

*   Explain the user how to send a command with parameters (e.g. /newpoll question answer1 answer2). May be appealing for hardcore users but lacks modern day polish.
*   Guide the user through a step-by-step process. ‘Please send me your question’, ‘Cool, now let’s add the first answer option‘, ’Great. Keep adding answer options, then send /done when you‘re ready’.

The last option is definitely more attractive. And if you use [ForceReply](#forcereply) in your bot‘s questions, it will receive the user’s answers even if it only receives replies, commands and mentions — without any extra work for the user.

#### [](#inputfile)InputFile

This object represents the contents of a file to be uploaded. Must be posted using multipart/form-data in the usual way that files are uploaded via the browser.

##### [](#resending-files-without-reuploading)Resending files without reuploading

There are <b>two ways</b> of sending a file (photo, sticker, audio etc.). If it‘s a new file, you can upload it using multipart/form-data. If the file is already on our servers, you don’t need to reupload it: each file object has a <b>file_id</b> field, you can simply pass this <b>file_id</b> as a parameter instead.

*   It is not possible to change the file type when resending by <b>file_id</b>. I.e. a <a href="#video">Video</a> can't be [sent as a photo](#sendphoto), a [photo](#photosize) can't be [sent as a document](#senddocument), etc.
*   It is not possible to resend thumbnails.
*   Resending a photo by <b>file_id</b> will send all of its [sizes](#photosize).