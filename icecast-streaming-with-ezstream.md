For all you Internet radio fans, here's a fun one: broadcasting the album.

First, you'll need a server running `icecast2`. I won't go into the details of configuring it, as there is such [nice documentation](http://icecast.org/docs/icecast-latest/) online. 

Let's assume for the time being:
 * you're running it on port 8000 of 192.168.1.100 on your local network
 * you have your router properly configured to allow external traffic in to that port on that machine (e.g. with port forwarding)
 * you have some pointer on the web to it, say a dynamic dns like [freedns](https://freedns.afraid.org/) or a page of the netcat website like netcat.co/radio
 * the name of your stream will be netcat
 * you are pointing to 192.168.1.100/netcat
 * you have the netcat kernel module compiled and inserted

Given that you can handle the server setup and netcat install, you need to install `ezstream` which, at least on Debian-based OSes is:
``` sh
$ sudo apt-get update && sudo apt-get -y install ezstream
```

Next, you'll need a config file, let's say ~/netcat.xml:
``` xml
<ezstream>
    <url>http://192.168.1.110:8000/netcat</url>
    <sourcepassword>yourpassword</sourcepassword>
    <format>VORBIS</format>
    <filename>stdin</filename>
    <stream_once>1</stream_once> <!-- must do for stdin -->
<!-- the rest are optional -->
    <svrinfoname>netcat</svrinfoname>
    <svrinfourl>http://netcat.co</svrinfourl>
    <svrinfogenre>geek</svrinfogenre>
    <svrinfodescription>nevermind the CD/DVDs, here's kernel modules!</svrinfodescription>
    <!-- the following taken from mplayer. not sure it's right -->
    <svrinfobitrate>104.8</svrinfobitrate>
    <svrinfochannels>2</svrinfochannels>
    <svrinfosamplerate>22050</svrinfosamplerate>
    <svrinfopublic>1</svrinfopublic>
</ezstream>
```

Next, broadcast:
``` sh
$ ezstream -c ~/netcat.xml < /dev/netcat
```

Now the whole world can hear you, e.g.:
``` sh
$ mplayer -cache 2000 -playlist http://netcat.co/radio/netcat.m3u
```