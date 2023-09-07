Only moderators may set AutoMod rules and only for communities where they are a mod themselves. 

_Example:  
Bob is a mod in c/memes. Bob is allowed to enable the AutoMod and set its rules in c/memes.  
However Bob is NOT a moderator in c/general, so he won't be able to set any rules in that community._

# Prerequisites

Before any AutoMod configuration rule can be submitted, **the bot needs to be a moderator** in the target community. As a pre-release measure, it will be necessary to manually comment on the target community from the AutoMod's account and manually appoint it as a moderator. This process will be automated in further releases.

# Interacting with the bot

Interaction happens through Lemmy DMs, accessible through the "Send Message" button (not "Send Secure Message"!) on the bot's profile.

![immagine](https://github.com/ornato-t/lemmy-automoderator/assets/53061271/49d40f6e-a9dc-43f7-8c10-4bca95c8045b)

Configurations should be set up in the form of JSON objects. The content of the object will be discussed in the [syntax](#syntax) paragraph.

Once an object containing one or more rules has been written, it should be pasted in the message box without any further formatting. The bot will then process it and reply to the message with either an error message or a confirmation. Error messages will be discussed in the [error handling](#error-handling) paragraph.

![immagine](https://github.com/ornato-t/lemmy-automoderator/assets/53061271/e70b1925-a228-48f9-9484-5c510abc2744)

# Syntax

The syntax of configurations follows a strict set of rules to unambiguously highlight what is a valid configuration and what isn't.

Currently, the AutoMod allows four configuration options:
- [comment.json](https://github.com/ornato-t/lemmy-automoderator/wiki/Comment), dictates the removal of comments
- [post.json](https://github.com/ornato-t/lemmy-automoderator/wiki/Post), dictates the removal of posts
- [exception.json](https://github.com/ornato-t/lemmy-automoderator/wiki/Exception), lists exceptions to the two aforementioned rules
- [mention.json](https://github.com/ornato-t/lemmy-automoderator/wiki/Mention), describes commands available to the moderators to easily "pin" and "lock" posts

All rules include a `rule` field, detailing which of the four configuration options it represents  
(can be one of `"comment","post","exception",mention"`).

Each of these configurations has to follow a JSON schema, available in this [repository](https://github.com/ornato-t/lemmy-automoderator/tree/master/src/schemas). Various examples of valid configurations are also available in the [lemmy-automoderator-examples](https://github.com/ornato-t/lemmy-automoderator-examples) repository.

Optionally, a `$schema` proprety might be added. This will add JSON schema support (automatic, real time validation) in code editors like [Visual Studio Code](https://code.visualstudio.com/), therefore this is the reccomended setup for writing new rules. An online editor is also available at [this](https://vscode.dev/github/ornato-t/lemmy-automoderator-examples) link (requires a GitHub account).

# Multiple rules
Instead of inserting a single rule per message, it is also possible to send an array of JSON objects containing multiple rules in a single message.

A detailed guide on how to do so is available in the [Inserting multiple rules](https://github.com/ornato-t/lemmy-automoderator/wiki/Insertng-multiple-rules) page.