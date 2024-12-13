This lists shows and describes all options inside the `config.json` used by Rambot.

* `prefix`: The prefix users must write at the start of the message for it to be recognized as a command to Rambot.
  By default, this is `!`, so a command would look something like `!connect`.
  If we were to change this to `~`, the command would be `~connect`.

  This property is optional and if not set, prefix commands will be disabled.
* `allow_slash_commands`: If set to `true`, users can use slash-commands (e.g. `/connect`), otherwise they are not allowed.
  By default, it is enabled.
  Note to be able to use any commands, either this must be `true` or `prefix` must be set to some value.
* `token`: The Discord API token to authenticate as a Discord app.
  See the [Getting Started](https://github.com/florian1345/rambot/wiki/Getting-Started) guide on how to obtain this.
* `owners`: An array of Discord user IDs.
  Every user in this list is considered an owner of the bot and is allowed to run priviledged commands.
  See the [Getting Started](https://github.com/florian1345/rambot/wiki/Getting-Started) guide on how to obtain user IDs.
* `plugin_directory`: The path to the directory from which Rambot loads plugins.
  Put plugin files (`*.so`/`*.dll`) in this directory.
* `plugin_config_directory`: Some plugins construct dedicated configuration files for themselves.
  Rambot instructs the plugins to put these files into the directory specified here.
* `state_directory`: The path to the directory where Rambot stores server-specific internal state that allows it to keep track of configurations (such as layers and effects) across launches.
* `root_directory`: The root directory for file-system-based plugins as described in he [Getting Started](https://github.com/florian1345/rambot/wiki/Getting-Started) guide.
* `allow_web_access`: If this is `true`, plugins are allowed to access the internet.
If it is `false`, Rambot instructs plugins not to access the internet.
**It is up to the plugins to satisfy this requirement.
The bot cannot enforce it absolutely.**
* `log_level_filter`: Controls the lowest priority of log entries that are still added to the log.
Different values are as follows.
  * `off`: No logs are made.
  * `error`: Only critical errors when something definitely does not work are logged.
  * `warn`: Warnings about things which are probably wrong and everything logged in `error` is logged.
  * `info`: General information about the bot's activities and everything logged in `warn` is logged.
  * `debug`: Detailled debug information about the bot's activities and everything logged in `info` is logged.
  * `trace`: Every log event is logged.