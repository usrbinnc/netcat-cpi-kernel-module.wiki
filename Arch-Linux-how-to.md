# AUR
Netcat - Cycles Per Instruction is available from the AUR: https://aur.archlinux.org/packages/netcat-cpi-git/

# Installing manually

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
write:  
`default_driver=pulse`

5. Listen & enjoy:  
`$ ogg123 - < /dev/netcat`

2147483647. [ROT13]  
Sbe rira zber sha, naq fbzr irel avpr ivfhnyf, hfr:  
`$ fhqb cnpzna -F sszcrt`  
`$ sscynl - < /qri/argpng`  
Cerff S gb tb shyyfperra... :-)