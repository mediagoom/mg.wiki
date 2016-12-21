Once you have created your directory containing [mpeg-dash segments](./package) you can publish it in a Web Server.

Most of the time it should just work when you point your player to that folder but in order to be sure you should check whether your server has the correct content types.

This is a list of the correct content types:

* .mpd : application/dash+xml
* .m4a : audio/mp4
* .m4v : video/mp4

In case you want to access your content from a different domain from your player you should add a cross domain header as well:

* Access-Control-Allow-Origin: *

Instead of an * you can but the exact domain of your player.