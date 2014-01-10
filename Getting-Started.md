# How To Install

**Even Easier Install**

http://jamstash.com

Beta: http://jamstash.com/beta

**Easy Install**

Install the Chrome App from the Chrome Web Store.
[https://chrome.google.com/webstore/detail/minisub/jccdpflnecheidefpofmlblgebobbloc](https://chrome.google.com/webstore/detail/minisub/jccdpflnecheidefpofmlblgebobbloc)

**Permissions**
* You will have to allow "Access your data on all websites". This is required because your Subsonic server could be at any URL `http://*/*` or `https://*/*` 
* I NEVER access, read, modify, store, or transmit your personal data.
* [https://github.com/tsquillario/Jamstash/blob/master/manifest.json](https://github.com/tsquillario/Jamstash/blob/master/manifest.json)
* Chrome Issue: [http://code.google.com/p/chromium/issues/detail?id=158004](http://code.google.com/p/chromium/issues/detail?id=158004)

**Manual Install**

1. Create a folder under the Subsonic install directory (eg. Jamstash) 
   - Windows: C:\subsonic\jetty\[numbers]\webapp
   - Mac OSX: /Library/Application Support/Subsonic/jetty/<num>/webapp
   - Linux: /var/subsonic/jetty/[numbers]/webapp
2. Download the latest Source from [https://github.com/tsquillario/Jamstash](https://github.com/tsquillario/Jamstash)
3. Copy the contents of the zip file into the created directory 
4. Go to http://hostname:port/Jamstash, if you're not already logged in you will be redirected to the Subsonic login page. Login, be sure to click "Remember Me" to stay logged in. After you login go to the the URL again.

# Troubleshooting

_I don't know what to enter for the Server?_
It's typically the same URL you use to access the normal Subsonic web interface: Subsonic Server URL Ex: http://host:port/subsonic

_When I launch the Chrome App none of my artists are showing up?_
First, make sure your Username, Password & Server are correct. Secondly, if you configured your server to use HTTPS and it's using a self-signed certificate you will either have to install it into your browser or use the Manual Install procedures above so you can accept the Certificate warning.

_How do I get a look at the beta/demo site?_ http://tsquillario.github.io/Jamstash

_How do I sign up for the Beta Chrome App?_ http://forum.subsonic.org/forum/viewtopic.php?f=12&t=10434