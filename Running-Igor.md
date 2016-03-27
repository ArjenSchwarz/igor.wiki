# Lambda function

For the Lambda function, Igor uses a NodeJS wrapper to pass the information on to the binary. It will then call the binary with the request provided as a JSON encoded argument.

# Server mode

You can run Igor in server mode. This means that it will listen for all calls on port 8080 and respond to these.

`./main -server`

# From the command line

You can call Igor from the command line as well. You will then need to emulate the information passed along by the NodeJS wrapper. In the repository's bin folder there is a *testcommand.sh* script which takes a single argument and passes this on as part of the complete information. It is recommended to use this.