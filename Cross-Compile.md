### Prepare sysroot
`git clone https://github.com/RSATom/RaspberryPi.git ~/RaspberryPi`  
`cd ~/RaspberryPi && ./sysroot-sync.sh`

### Cross Compile with `cmake`
`sudo apt install g++-arm-linux-gnueabihf gdb-multiarch`  
`cmake -DCMAKE_TOOLCHAIN_FILE=~/RaspberryPi/rpi-toolchain.cmake`