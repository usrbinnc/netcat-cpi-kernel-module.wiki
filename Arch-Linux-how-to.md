--- How to do it in Arch ---

Install some needed packages:  
`$ pacman -S git linux-headers vorbis-tools`  

Download and compile:  
`$ git clone https://github.com/usrbinnc/netcat-cpi-kernel-module.git`  
`$ cd netcat-cpi-kernel-module`  
`$ make`

Load the module:  
`$ sudo insmod netcat.ko`  

Set audio device for playback:  
`$ sudo nano /etc/libao.conf`  
`default_driver=pulse`

Listen & enjoy:  
`$ ogg123 - < /dev/netcat`
