### Mount image
`sudo losetup -f --show -P 2017-11-29-raspbian-stretch.img`  
`sudo losetup -d /dev/loop0`

### Run
```
./qemu/build/arm-softmmu/qemu-system-arm -M raspi2 -kernel ./kernel7.img \
  -dtb ./bcm2709-rpi-2-b.dtb -sd ./2017-11-29-raspbian-stretch.img \
  -serial stdio \
  -append "$(<cmdline.txt)"
```

after first boot `cmdline.txt` inside image will be updated