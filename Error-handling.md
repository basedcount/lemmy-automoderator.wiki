The AutoMod has several built in error handlers with custom error messages to simplify the troubleshooting process.

All of the following messages are possible answers that a moderator might receive after having attempted to add a new AutoMod rule, by sending a message to the bot.

# Error messages
## Incorrect schema
The schema of one or more of the submitted configurations doesn't match any of the expected JSON schemas. This is likely caused by an error on your end while configuring the AutoMod. Make sure to double check the rule you are trying to write, compare it to the many examples presented in this wiki and the expected [JSON schema](https://github.com/ornato-t/lemmy-automoderator/tree/master/src/schemas) found within this repository.

To help you fix this error you can also add a `$schema` proprety to your rule and use either Visual Studio Code or the [online editor](https://vscode.dev/github/ornato-t/lemmy-automoderator-examples) to validate it. Add one of the following lines to your rule, in accordance with the `rule` field you are trying to set:

**Comment:**
```json
{
    "$schema": "https://raw.githubusercontent.com/ornato-t/lemmy-automoderator/master/src/schemas/comment.json",
    "rule": "comment",
    [...]
}
```

**Post:**
```json
{
    "$schema": "https://raw.githubusercontent.com/ornato-t/lemmy-automoderator/master/src/schemas/post.json",
    "rule": "post",
    [...]
}
```

**Exception:**
```json
{
    "$schema": "https://raw.githubusercontent.com/ornato-t/lemmy-automoderator/master/src/schemas/exception.json",
    "rule": "exception",
    [...]
}
```

**Mention:**
```json
{
    "$schema": "https://raw.githubusercontent.com/ornato-t/lemmy-automoderator/master/src/schemas/mention.json",
    "rule": "mention",
    [...]
}
```

## Community not found
The community for which you are trying to add a rule doesn't exist on the local instance. This might be either because it does exist but it's hosted on a different instance or because you are writing its name incorrectly.

The `"community"` field should be filled with the `name` of a community, not its `displayed_name`. In other words, for the community displayed in this picture you should write "lemmy_support", not "Lemmy Support".

![immagine](https://github.com/ornato-t/lemmy-automoderator/assets/53061271/968f43b7-73f2-4a8d-90a5-2fb053a972fa)


## You are not a moderator
Only moderators may specify AutoMod rules. 

## AutoMod is not a moderator

## Error while processing AutoMod configuration

# Error handling with multiple rules
