### create SD from image
`sudo dd bs=4M if=2017-11-29-raspbian-stretch-lite.img of=/dev/sdc conv=fsync status=progress`

### crosscompile with `cmake`

`cmake -DCMAKE_TOOLCHAIN_FILE=~/RaspberryPi/rpi-toolchain.cmake`