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
- [comment.json](#comment), dictates the removal of comments
- [post.json](#post), dictates the removal of posts
- [exception.json](#exception), lists exceptions to the two aforementioned rules
- [mention.json](#mention), describes commands available to the moderators to easily "pin" and "lock" posts

All rules include a `rule` field, detailing which of the four configuration options it represents (can be one of `"comment","post","exception",mention"`).

Each of these configurations has to follow a JSON schema, available in this [repository](https://github.com/ornato-t/lemmy-automoderator/tree/master/src/schemas). Various examples of valid configurations are also available in the [lemmy-automoderator-examples](https://github.com/ornato-t/lemmy-automoderator-examples) repository.

Optionally, a `$schema` proprety might be added. This will add JSON schema support (automatic, real time validation) in code editors like [Visual Studio Code](https://code.visualstudio.com/), therefore this is the reccomended setup for writing new rules. An online editor is also available at [this](https://vscode.dev/github/ornato-t/lemmy-automoderator-examples) link (requires a GitHub account).

## Comment

A **Comment** rule prescribes the automated removal of a comment, based on its content.

```json
{
    "rule": "comment",
    "community": "memes",
    "match": "pizza",
    "type": "exact",
    "whitelist_exempt": false,
    "mod_exempt": false,
    "message": "Your comment has been removed because discussions about pizza are prohibited in this community",
    "removal_reason": "Said the word 'pizza'"
}
```
**Explanation:**  
This rule removes all comments containing the word "pizza" posted in the community c/memes. The bot will then reply to the removed comment explaining that it was removed because discussion about pizza are prohibited. Lastly, it will report the removal in the modlog giving "Said the word 'pizza'" as a removal reason. This rule will be valid for all users, including whitelisted users and moderators.

### Keys

|Field Name|Type|Description|
|---|---|---|
| `community` | string | Community where the rule will be active |
| `match` | string | Depending on the value of `type` it should be either a string or a [Regular Expression](https://regex101.com/) |
| `type` | string, either `"regex"` or `"exact"` | Type of filter applied in `match`. If the filter is set to "regex", `match` will be treated as a [Regular Expression](https://regex101.com/); if set to "exact" all comments containing the string specified in `match` will be removed |
| `whitelist_exempt` | boolean, either `true` or `false` | Set to `true` if whitelisted users should be exempt from the rule. See [Exception](#exception) for more information on the whitelist |
| `mod_exempt` | boolean, either `true` or `false` | Set to `true` if community moderators should be exempt from the rule |
| `message` | string or `null` | The message with which the bot will reply to the removed content. If set to `null` no reply will be sent |
| `removal_reason` | string or `null` | The removal reason which will appear in the modlog. If set to `null` the reason will be left empty |

_Note: when `type` is set to `"exact"`, the search will NOT be CaSe SeNsItIvE. In other words, comments including the word "pizza" will get removed, but comments including the word "Pizza" will NOT._

### Additional examples
**Bad words**

```json
{
    "rule": "comment",
    "community": "general",
    "match": "/stink|fudge/",
    "type": "regex",
    "whitelist_exempt": true,
    "mod_exempt": false,
    "message": "Watch your language!",
    "removal_reason": null
}
```

**Explanation:**  
This rule removes all comments containing either the word "stink" or the word "fudge" posted in the c/general community. When it does so, it also warns telling them to watch their language. The removal reason in the modlog is left blank. Whitelisted users are immune to this rule, so they will be able to use the words "stink" and fudge" freely, however moderators are not, so their comments will be removed.  
This example uses a match based on a Regular Expression.

**Prequel posting**
```json
{
    "rule": "comment",
    "community": "starwars",
    "match": "/high ground/i",
    "type": "regex",
    "whitelist_exempt": false,
    "mod_exempt": true,
    "message": null,
    "removal_reason": null
}
```

**Explanation:**  
This rule removes all comments containing the string "high ground", case insensitive. If the user is a moderator in the community their comment will NOT be removed, otherwise it will, even if the user is among those whitelisted in the community. The bot will NOT comment under the removed comment, nor specify a removal reason in the modlog.


## Post

A **Post** rule prescribes the automated removal of a post, based on its title, its content or the link attached to it.

The structure of the rule remains largely unchanged from the **Comment** rule, having only one additional field not present in the former: the `field` key.

```json
{
    "rule": "post",
    "community": "memes",
    "field": "title",
    "type": "exact",
    "match": "pizza",
    "whitelist_exempt": false,
    "mod_exempt": false,
    "message": "Your post has been removed because discussions about pizza are prohibited in this community",
    "removal_reason": "Said the word 'pizza'"
}
```

**Explanation:**  
This rule removes all posts containing the word "pizza" in their title, posted in the community c/memes. The bot will then reply to the removed post explaining that it was removed because discussion about pizza are prohibited. Lastly, it will report the removal in the modlog giving "Said the word 'pizza'" as a removal reason. This rule will be valid for all users, including whitelisted users and moderators.

### Keys

Same as [Comment](#comment), save for one additional key:

|Field Name|Type|Description|
|---|---|---|
| `field` | string, either `"title"`, `"body"`, `"link"` or their [combinations](rules-on-multiple-fields) | Field or fields to be checked by the rule |

_Example: the sample rule posted above will remove all posts containing the word "pizza" in their title, but it will NOT remove those containing the word "pizza" in their body, such as a text post saying "I really like pizza" NOR their links, such as attaching the URL "pizza.example.com"._

_To remove these last two occurrences, the bot will require two additional rules with respectively  `"field": "body"` and `"field": "link"`, or a single [rule on multiple fields](rules-on-multiple-fields)._

### Rules on multiple fields

Suppose you wanted to create a rule to remove a post if a keyword was included in either its title, body or link. Instead of having to create multiple rules for separate fields, you can use the shorthand `+` operator in the `field`, allowing you to combine multiple fields.

The order of the fields isn't important.

```json
{
    "rule": "post",
    "community": "general",
    "field": "body+title+link",
    "type": "exact",
    "match": "cat",
    "whitelist_exempt": false,
    "mod_exempt": false,
    "message": null,
    "removal_reason": null
}
```

**Explanation:**  
This rule automatically removes all posts containing the word "cat" in either their title, body or link.

### Additional examples

**Discord link**

```json
{
    "rule": "post",
    "community": "general",
    "field": "link",
    "type": "exact",
    "match": "discord",
    "whitelist_exempt": true,
    "mod_exempt": true,
    "message": "To avoid spam, Discord links are automatically removed",
    "removal_reason": "Contained a Discord link"
}
```

**Explanation:**  
This rule automatically removes all posts whose link contains the word "discord". This means that any post with a `https://discord.com` URL will be removed, however posts with the word "discord" in their title or body will NOT be removed. This rule is lifted for whitelisted users and moderators.


**Bad word**

```json
{
    "rule": "post",
    "community": "general",
    "field": "title+body",
    "type": "regex",
    "match": "/frick/i",
    "whitelist_exempt": false,
    "mod_exempt": false,
    "message": "Watch your language!",
    "removal_reason": null
}
```

**Explanation:**  
This rule automatically removes all posts containing the word "frick" (case insensitive) in their title or body. It's an example of a [rule on multiple fields](rules-on-multiple-fields).

## Exception
An **Exception** rule adds a user to a community's **whitelist**, making them immune to some **Comment** and **Post** rules.

```json
{
    "rule": "exception",
    "community": "general",
    "user_actor_id": "https://lemmy.ml/u/Bob"
}
```

**Explanation:**  
This rule adds a user named Bob to the whitelist of the c/general community. This means that all **Comment** and **Post** rules for c/general with `"whitelist_exempt": true` will be ignored for comments and posts created by Bob.

### Keys

| Field Name      | Type   | Description                                 |
| --------------- | ------ | ------------------------------------------- |
| `community`     | string | Community where the rule will be active     |
| `user_actor_id` | string | Link to the profile of the whitelisted user |


## Mention
A **Mention** rule adds commands for community moderators, allowing them to quickly lock or pin a post by replying to it.

Only moderators will be able to run the commands set with this rule.

```json
{
    "rule": "mention",
    "community": "general",
    "command": "!lock",
    "action": "lock",
    "message": "As requested, I am locking this message"
}
```

Sample message:
```
from u/Bob (moderator):

@AutoMod@lemmy.ml, please !lock this post's comment section.
```

**Explanation:**  
This rule locks a post's comment section when a moderator posts a comment containing both a mention to the AutoMod, as well as the "!lock" command.

### Keys

| Field Name  | Type                               | Description                                                                                             |
| ----------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `community` | string                             | Community where the rule will be active                                                                 |
| `command`   | string                             | Command to trigger the rule. Must be contained in the mentioning comment.                               |
| `action`    | string, either `"lock"` or `"pin"` | Action that the bot should take. Either lock its comment section or pin the post to the top of the community |
| `message`   | string or `null`                   | The message with which the bot will reply to the request. If set to `null` no reply will be sent        |

### Additional Examples

**Pin a post**

```json
{
    "rule": "mention",
    "community": "general",
    "command": "!pin",
    "action": "pin",
    "message": "As requested, I am pinning this message"
}
```

Sample message:
```
from u/Bob (moderator):

Hey @AutoMod@lemmy.ml, please !pin this post.
```

**Explanation:**  
This rule pins (features) a post to the top of a community. Moderators like Bob will be able to pin posts by using the `!pin` command.

**Lock a post (custom command)**

```json
{
    "rule": "mention",
    "community": "general",
    "command": "!close_comment_section",
    "action": "lock",
    "message": null
}
```

Sample message:
```
from u/Bob (moderator):

I am disabling this post's comment because you guys cannot behave. 
@AutoMod@lemmy.ml !close_comment_section
```

**Explanation:**  
This rules works just like the first example but with a custom command. Moderators are free to pick the names for their commands when editing the configuration.

# Error handling