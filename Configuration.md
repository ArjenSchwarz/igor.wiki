Apart from the global settings, your configuration depends on the plugins you have enabled. Please see the list of plugins for what you can configure there.

# Providing the configuration

There are 3 ways to provide configuration to Igor.

## config.yml

Using YAML, you can have a config.yml file placed in the same directory as Igor. As the most human readable option, that is the way examples are shown in this wiki.

## config.json

If you prefer to use JSON, you can create a config.json file instead and store the documentation in there.

## environment variable

Mainly intended for use with the [Docker container](https://hub.docker.com/r/arjenschwarz/igor), you can provide the configuration by way of an environment variable called `IGOR_CONFIG`. This needs to be provided as JSON.

# Global configuration

The global configuration options are:

* token: the API token provided by Slack.
* kms (optional): A boolean indicating whether any tokens and/or passwords are encrypted using AWS KMS.
* defaultlanguage (optional): The name of the fallback language, this needs to be one that is defined in the language directory, defaults to "english".
* languagedir (optional): The location of the language files, defaults to "language".
* blacklist (optional): A list of the short names of the plugins you want to disable. Don't use this together with the whitelist.
* whitelist (optional): A list of short names of the plugins you want to enable, if you use this every plugin not in here will be disabled. Don't use this together with the blacklist.

```yaml
token: YOUR_SLACK_TOKEN
kms: true
defaultlanguage: english
languagedir: language
blacklist: ["weather"]
whitelist: ["status"]
```