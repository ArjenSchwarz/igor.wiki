Installation depends on how you wish to run it, either as a Lambda function or acting as its own server. The only thing in common is the Slack part.

# Configure Slack

Follow these steps to configure the slash command in Slack:

1. Navigate to https://your-team-domain.slack.com/services/new
2. Search for and select "Slash Commands".
3. Enter a name for your command (I recommend igor) and click "Add Slash Command Integration".
4. Copy the token string from the integration settings and use this in the configuration for Igor.
5. Provide the URL for Igor. This is either the URL of the Lambda function as described in the installation or the URL of your Igor server.


# Lambda

The easiest way to do the Lambda installation is by using the provided [installation package](https://github.com/ArjenSchwarz/igor/releases/download/latest/installation.zip). This contains a [README file](https://github.com/ArjenSchwarz/igor/blob/master/installation/README.md) with all the necessary steps and a couple of scripts to make the process easier.

# Server

The easiest way to run it in server mode is to use the [Docker container](https://hub.docker.com/r/arjenschwarz/igor). Instructions on using the container are to be found at that URL.