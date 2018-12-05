### Write image to SD card
`sudo dd bs=4M if=2018-11-13-raspbian-stretch-lite.img of=/dev/sdc conv=fsync status=progress`

### Enable ssh access
Create empty `ssh` file on `boot` partition.

### Prepare sysroot
Run `sysroot-sync.sh`

### Copy ssh key
`sshpass -p "raspberry" ssh-copy-id pi@raspberrypi`

### Cross Compile with `cmake`
`sudo apt install g++-arm-linux-gnueabihf gdb-multiarch`  
`cmake -DCMAKE_TOOLCHAIN_FILE=~/RaspberryPi/rpi-toolchain.cmake`