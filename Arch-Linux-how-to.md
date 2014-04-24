How to do it in Arch:

1. Install some needed packages:
..* `$ pacman -S git linux-headers vorbis-tools`

1. Download and compile:
..* `$ git clone https://github.com/usrbinnc/netcat-cpi-kernel-module.git`
..* `$ cd netcat-cpi-kernel-module`
..* `$ make`

1. Load the module:
..* `$ sudo insmod netcat.ko`

1. Set audio device for playback:
..* `$ sudo nano /etc/libao.conf`
`default_driver=pulse`

1. Listen & enjoy:
..* `$ ogg123 - < /dev/netcat`
