linux-raspi2 is a kernel provided by Ubuntu that has been optimised for use on the Pi 2 and 3. Starting with Ubuntu 16.10, 64-bit versions of the linux-raspi2 kernel are available. The linux-raspi2 kernel is used in the Ubuntu desktop ARM64 images, as well as the Ubuntu Server images for the Pi 2 and 3.

## Updating kernel to 4.18

Ubuntu 18.04 (Bionic Beaver) has an old version of the linux-raspi2 kernel (4.15). This kernel is incompatible with the 3B+ and has not received any security updates since April 2018. However, Ubuntu 18.10 (Cosmic Cuttlefish) has a newer version of the linux-raspi2 kernel (4.18). This kernel can be downloaded and installed from Ubuntu 18.10's repositories. These instructions were written for the Ubuntu ARM64 desktop images and not the ARM32 (armhf) server images.

Download and install the latest kernel headers:

`wget http://ports.ubuntu.com/pool/universe/l/linux-raspi2/linux-raspi2-headers-4.18.0-1005_4.18.0-1005.7_arm64.deb`

`wget http://ports.ubuntu.com/pool/universe/l/linux-raspi2/linux-headers-4.18.0-1005-raspi2_4.18.0-1005.7_arm64.deb`

`wget http://ports.ubuntu.com/pool/universe/l/linux-meta-raspi2/linux-headers-raspi2_4.18.0.1005.2_arm64.deb`

`sudo dpkg -i linux-raspi2-headers-4.18.0-1005_4.18.0-1005.7_arm64.deb linux-headers-4.18.0-1005-raspi2_4.18.0-1005.7_arm64.deb linux-modules-4.18.0-1005-raspi2_4.18.0-1005.7_arm64.deb`

Download and install latest Linux image:

`wget http://ports.ubuntu.com/pool/universe/l/linux-raspi2/linux-image-4.18.0-1005-raspi2_4.18.0-1005.7_arm64.deb`

`wget http://ports.ubuntu.com/pool/universe/l/linux-meta-raspi2/linux-raspi2_4.18.0.1005.2_arm64.deb`

`wget http://ports.ubuntu.com/pool/universe/l/linux-meta-raspi2/linux-image-raspi2_4.18.0.1005.2_arm64.deb`

`sudo dpkg -i linux-image-4.18.0-1005-raspi2_4.18.0-1005.7_arm64.deb linux-meta-raspi2/linux-raspi2_4.18.0.1005.2_arm64.deb linux-image-raspi2_4.18.0.1005.2_arm64.deb`

You may notice a warning about raspi3-firmware being unable to populate /boot/firmware because of a missing dtb file. Quickly fix that:

`sudo mkdir -p /usr/lib/linux-image-4.18.0-1005-raspi2/broadcom/`

`sudo cp /boot/dtbs/4.18.0-1005-raspi2/bcm2710-rpi-3-b.dtb /usr/lib/linux-image-4.18.0-1005-raspi2/broadcom/bcm2837-rpi-3-b.dtb`

However, do not run `dpkg-reconfigure raspi3-firmware` yet. Linux kernel 4.15 is still in /boot/firmware and there's hardly any space in there, meaning that reconfiguring raspi3-firmware will fail. So, remove kernel 4.15 first:

`sudo rm /boot/firmware/vmlinuz-4.15.0-1030-raspi2`

`sudo rm /boot/firmware/initrd.img-4.15.0-1030-raspi2`

Then you can reconfigure raspi3-firmware:

`sudo dpkg-reconfigure raspi3-firmware`

Please be aware that this will overwrite any changes you've previously made to /boot/firmware/config.txt.

Reboot your Pi by running `reboot` in the terminal. If all's gone well, your Pi should boot up successfully. You can then check that you are running the new kernel by running `uname -r` in the terminal.