While called a roadmap, this is more of a list of things that I would like to build for Igor at one point or another. No particular order is in place, and it will depend on what I (or anyone else) would like to work on. Some things are easy, some hard.

# General

* A "brag" command for making a private command public. For example, prefixing the command with an exclamation point (`/igor !help`) that will then show the result in public instead of private. The idea is to make this a general functionality, so it would need to be taken care of by the handler.
* Support for KMS. Currently all configuration keys etc. are provided unencrypted, this should not be the only way.
* Better error handling/logging. Most failures won't provide any information about what's wrong. This is fine to the user (or could be changed with a config setting), but at least there should be good debug information available.
* Standalone plugins. Make it possible to use plugins that aren't embedded in the main binary.
* Make a "bot" flag that will allow Igor to run as a proper always on bot.
* Build something for limiting commands to certain channels/users
* Write more unit tests

# Plugin ideas

* GitHub, repo/user information, search, etc
* (Random) Tumblr, allow to provide a specific url and display that the same way the random ones are displayed.
* AWS, show information about your infrastructure or even run commands. Would definitely need to depend on the user limitation
* Giphy/Image/Video searches (the usual stuff)
* Google Analytics, get information about your sites, etc.