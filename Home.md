Welcome to the flauntbot wiki!

# Contents

- [[Comparison of existing bots]]
- [Comparison of MTProto to Bot API](https://docs.pyrogram.org/topics/mtproto-vs-botapi) (external link with important takeaway: bot api makes you a client of a client and imposes special restrictions)
- https://telegram.org/faq#q-can-i-get-telegram-39s-server-side-code -- explains why having source code for software someone else is running doesn't help you totally/perfectly verify its security implications (although it is still very helpful, which should be noted)

# About bots, users, and privacy
0. https://telegram.org/faq#q-are-bots-safe
1. Most bots are useless without "Access to messages", which allows them to see all (non-bot) messages. Consider: what use is a bot that can identify banned material in a group, if it can't see that material? What use is a bot that does one thing to every message (like listen for a keyword), if it can't see the messages?
2. Following 1, most bots can see all messages in a group (except those from bots)
3. Most bots are not "FOSS", meaning you can't study the code or run modified versions. You should assume that the operator is logging all the chat messages. Do you trust the operator?
4. Even if the code is publicly available, how do you know that the published code is also the running code you're interacting with? Do you trust the operator?
5. Even if the bot does NOT have access to all the messages, it's possible that someone at telegram does. Although telegram is said to resist all efforts at snooping by law enforcement, there are various kinds of logging and cloud databases. Do you trust telegram?
6. **You should assume that all users are running clients which save local databases containing all the messages they see in chat. The official clients all do, including the telegram-bot-api code. Do you trust the operator of a human? (tip: it's the same person, usually). There's little reason to trust a bot much more or less than you will trust a human with the same access.** The only difference is, the bot operator may or may not even be aware that your group exists. If he's in the group, and his bot is running in a secure location, then who cares? Private messages of course should be considered separately to group messages.

Following from 6, here are some rules if you have some kind of opsec/comsec requirement and are considering using bots:
1. Ensure that the bot operator is present in the chat, or at least accountable to you in your organisation. This moots point 2...
2. Consider the bot to be an avatar of its operator, in any chat, including private chats. If several people have access to the bot token or its logs/database, then you can consider the bot's presence as effectively granting each of those people access to the conversation
3. Following from 2, private conversations with the bot are effectively private conversations with its owner/administrator(s)
4. The best bot (in this regard) is one you run yourself or one that you have total audit power over.

Having the bot token is only half the picture. If the bot is handling secrets, you need the source code! And you should be running it locally, or at least securely and privately. Keep it auditable. Of course, per above, if you trust the bot's admin in your chat, then you trust the bot, and vice versa.

I've heard it said elsewhere and it's a good motto:
_Trust is always a human decision._