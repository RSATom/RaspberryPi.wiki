### Write image to SD card
`sudo dd bs=4M if=2018-11-13-raspbian-stretch-lite.img of=/dev/sdc conv=fsync status=progress`

### Enable ssh access
Create empty `ssh` file on `boot` partition.

### Copy ssh key
`sshpass -p "raspberry" ssh-copy-id pi@raspberrypi`

### Prepare sysroot
`git clone https://github.com/RSATom/RaspberryPi.git ~/RaspberryPi`  
`cd ~/RaspberryPi && ./sysroot-sync.sh`

### Cross Compile with `cmake`
`sudo apt install g++-arm-linux-gnueabihf gdb-multiarch`  
`cmake -DCMAKE_TOOLCHAIN_FILE=~/RaspberryPi/rpi-toolchain.cmake`