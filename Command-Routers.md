# Command router

A command router can automatically route interactions to your command framework. The following routers are built in:
- [commands by aikar (ACFRouter)](https://github.com/aikar/commands)

To use a router simply set a `CommandRouter` instance as the listener when submitting a command. Example:

```java
ApplicationCommand myCommand = ...
CommandRouter myRouter = ...
JDASlashCommands.submitGlobalCommand(myCommand, myRouter);
```

## Creating your own router

Creatíng a router for your command framework is quite simple - Just extend the `CommandRouter` class and implement the `route()` method.

You can transform your interaction into a command string by calling the protected `makeCommandString(Interaction)` method. This will return the exact command the user entered. The prefix of the command can be changed by changing the protected `prefix` field.

Check out the [`ACFRouter`](https://github.com/cerus/jda-slash-commands/blob/master/src/main/java/de/cerus/jdasc/router/ACFRouter.java) if you want a better example.