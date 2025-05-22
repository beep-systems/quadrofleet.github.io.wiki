### Preparing the Client firmware for OpenIPC

1. You need some Linux-based system to compile the OpenIPC firmware, Ubuntu is recommended.
2. Download the OpenIPC firmware from [official repository](https://github.com/OpenIPC/firmware.git).
3. Install compilers:
   ```
   sudo apt install g++-arm-linux-gnueabihf
   ```
4. Download QuadroFleet-Masina project (`opt` branch) from [GitHub](https://github.com/beep-systems/quadrofleet-masina.git).
5. Build the client by running the following commands:
   ```
   cd quadrofleet-masina/client
   make clean
   make
   ```
6. Copy and replace the `quadrofleet-masina/client/drop` files from the QuadroFleet-Masina project to the OpenIPC firmware root folder.
7. Build the OpenIPC firmware by running the following commands:
   ```
   cd firmware
   make
   ```
8. Select `SSC30KQ_4G` or `SSC338Q_4G` as the target device and wait till the end of building.
9. The firmware will be generated in the `firmware/output/images` folder. The file names will be something like `rootfs.squashfs.ssc30kq` and
   `uImage.ssc30kq`.
10. How to flash these files, you can find in the [OpenIPC wiki](https://github.com/OpenIPC/wiki/blob/master/en/installation.md)
11. Since the image files are slightly non-standard in size, you must manually specify the block sizes for kernel and rootfs. Size of images (
    `0x1fdd68` or `0x8ea000`) may be different, `192.168.178.66` is IP of local tftp server.
   ```
   setenv serverip 192.168.178.66
   setenv kernsize 0x300000
   setenv rootaddr 0x350000
   setenv rootsize 0xA00000
   setenv rootmtd 10240k
   
   setenv bootargs 'console=ttyS0,115200 panic=20 root=/dev/mtdblock3 init=/init mtdparts=NOR_FLASH:256k(boot),64k(env),3072k(kernel),${rootmtd}(rootfs),-(rootfs_data) LX_MEM=${memlx} mma_heap=mma_heap_name0,miu=0,sz=${memsz}'
   saveenv
   tftp 0x21000000 uImage.ssc30kq
   sf probe 0; sf erase 0x50000 0x300000; sf write 0x21000000 0x50000 0x1fdd68
   
   tftp 0x21000000 rootfs.squashfs.ssc30kq
   sf probe 0; sf erase 0x350000 0xA00000; sf write 0x21000000 0x350000 0x8ea000
   saveenv
   reset
   ```
12. Alternatively, you can download the precompiled firmware from
    the [QuadroFleet website](https://quadrofleet.com/downloads/firmware/ssc30kq.bin) and flash it to the camera
    using [CH341A](https://de.aliexpress.com/item/1005006530290946.html) and [NeoProgrammer 2.2.0.10](https://quadrofleet.com/downloads/np.zip).
   ```
   Device: GD25Q128x [3.3V]
   Type: SPI NOR 25xx
   BitSize: 128 Mbits
   Manuf: GIGADEVICE
   Size: 16777216 Bytes
   Page: 256 Bytes
   ```
13. If you later want to update firmware, you can do it directly on OpenIPC camera.
    But first you need to connect to it via Ethernet cable.
    `192.168.178.66` is IP of a local webserver with new images.
    Terminal on the camera:
   ```
   cd /tmp
   curl -O http://192.168.178.66/rootfs.squashfs.ssc30kq
   curl -O http://192.168.178.66/uImage.ssc30kq

   soc=$(fw_printenv -n soc)
   sysupgrade --kernel=/tmp/uImage.${soc} --rootfs=/tmp/rootfs.squashfs.${soc} -z --force_ver -n
   ```
14. After flashing, the camera will boot into OpenIPC firmware. You can access the web interface by the IP address given by DHCP.
15. If you need to make some changes to the camera settings, you can do it directly in the web interface.

### Preparing the EC25-EU Modem (activating Ethernet (RNDIS) interface)

1. Plug the modem to the USB port of the PC.
2. Run Putty or any other terminal program and connect to the modem using COM-port and the following settings:
   ```
   Baud rate: 115200
   Data bits: 8
   Stop bits: 1
   Parity: None
   Flow control: None
   ```
3. Execute the following commands:
   ```
   AT+QCFG="usbnet",1
   AT+CFUN=1,1
   ```
    * `AT+QCFG="usbnet",1` enables the RNDIS interface.
    * `AT+CFUN=1,1` reboots the modem.
4. Wait for the modem to reboot.
5. After reboot, the modem should be recognized as a network device.