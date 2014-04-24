How to do it in Arch:

1. Install some needed packages:  
`$ sudo pacman -S git linux-headers vorbis-tools`  

2. Download and compile:  
`$ git clone https://github.com/usrbinnc/netcat-cpi-kernel-module.git`  
`$ cd netcat-cpi-kernel-module`  
`$ make`

3. Load the module:  
`$ sudo insmod netcat.ko`  

4. Set audio device for playback:  
`$ sudo nano /etc/libao.conf`  
Write: `default_driver=pulse` (just that)

5. Listen & enjoy:  
`$ ogg123 - < /dev/netcat`
