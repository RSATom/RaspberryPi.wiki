### create SD from image
`sudo dd bs=4M if=2017-11-29-raspbian-stretch-lite.img of=/dev/sdc conv=fsync status=progress`

### crosscompile with `cmake`
`sudo apt install g++-arm-linux-gnueabihf gdb-multiarch`  
`cmake -DCMAKE_TOOLCHAIN_FILE=~/RaspberryPi/rpi-toolchain.cmake`