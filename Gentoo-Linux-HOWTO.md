If you use Gentoo, then things seems to be very easy ;)

Clone the repo:
```bash
git clone git@github.com:usrbinnc/netcat-cpi-kernel-module.git
```
Emerge vorbis-tools. Make sure you have `ogg123` USE flag enabled (its default so, probably its already enabled).
```bash
sudo emerge -av vorbis-tools
These are the packages that would be merged, in order:

Calculating dependencies... done!
[ebuild   R    ] media-sound/vorbis-tools-1.4.0  USE="nls ogg123 -flac -kate -speex" 0 kB

Total: 1 package (1 reinstall), Size of downloads: 0 kB
```

Go inside project repo and, make it!
```bash
cd netcat-cpi-kernel-module
make
```
Load the newly created module
```bash
sudo insmod netcat.ko
```

And finally enjoy the music :D

```bash
aline@luiza-mouraria ~/Projects/netcat-cpi-kernel-module $ ogg123 - < /dev/netcat

Audio Device:   Advanced Linux Sound Architecture (ALSA) output

Playing: -
Ogg Vorbis stream: 2 channel, 22050 Hz
ao_alsa WARNING: sample rate 22050 not supported by the hardware, using 44100
Time: 00:13.37  ( 71.9 kbps)  Output Buffer  77.8%  
```



