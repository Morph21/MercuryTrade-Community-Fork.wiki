<b>Short version:</b> Linux and macOS support will be discontinued since 1.1.6 version.

<b>Long version:</b> I made a decision about not supporting Linux and macOS systems, and here you can read why

The main reason for that is that unix systems are working differently for transparency and opaque settings so it's not possible to make a click through windows (stash tab item highlight) since it's not the only problem with linux/macOS I won't support that OS. I will fix only errors which can crash the application but I won't fix some issues which were caused by system itself.

With macOS system there is similar problem like with linux but also another one, I simply don't have a macOS computer to test the changes. Sorry for that.

Down here is a list of known issues on Linux/macOS systems, if anyone do know a solutions for these problems feel free to share with me.

**Known issues:**

* (Linux) No sound notification, clicks etc.
* (Linux) Stash tab highlight is not clickable through
* (macOS) Stash tab highlight is not clickable through
* (Linux) ADR glithces while capturing one piece of screen and displaying it in another place.
* (Linux) Many minor graphic glitches like some random colored pixels etc.

**Linux/macOS shouldn't crash from version 1.1.6 onwards.**