This is the documentation of the Lemmy AutoMod bot. Before proceeding any further, make sure the AutoMod has been succesfully [installed](https://github.com/ornato-t/lemmy-automoderator/wiki/Installation) on your instance.

Note that for the time being, the AutoMod can only work on local communities. 

_Example: if the bot has been installed on [lemmy.ml](https://lemmy.ml), it won't be able to moderate communities hosted on [lemm.ee](https://lemm.ee) or other instances different from [lemmy.ml](https://lemmy.ml)._

Multiple instances of the AutoMod can coexist on the same Lemmy instance, provided they each have different accounts.

## Moderation
Moderation rules are written in JSON format, as specified in the [Moderation](https://github.com/ornato-t/lemmy-automoderator/wiki/Moderation) page. Various examples of the accepted syntax are available in the [lemmy-automoderator-examples](https://github.com/ornato-t/lemmy-automoderator-examples) repository.

There are four kinds of rules available:
- [Comment rules](https://github.com/ornato-t/lemmy-automoderator/wiki/Comment) 
- [Post rules](https://github.com/ornato-t/lemmy-automoderator/wiki/Post) 
- [Exception rules](https://github.com/ornato-t/lemmy-automoderator/wiki/Exception) 
- [Mention rules](https://github.com/ornato-t/lemmy-automoderator/wiki/Mention) 

## Administration
- [Discord integration](https://github.com/ornato-t/lemmy-automoderator/wiki/Discord-integration)