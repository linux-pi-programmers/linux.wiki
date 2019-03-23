# Steps to test PI AQM

1. Download Ubuntu Server 18.04, paste it in scripts folder
2. Run scripts. (requires qemu) ```sudo apt-get install qemu``` ```sudo apt-get install netperf```
	./scripts ubuntu-18.04.1-live-server-amd64.iso

3. While setting up the QEMU ubuntu server, set all usernames and passwords as "ubuntu"
	run ```sudo apt-get update``` and ```sudo apt-get upgrade``` after installation is done



make modules_install - standard
instead:
make INSTALL_MOD_PATH=<path to root (incl router)> modules_install

installs the kernel:
make install 
make INSTALL_PATH=<path to root (incl router)>/boot install


sudo ./close
qemu-system-x86_64 -m 1G --enable-kvm -hda router.qcow2 (in images)

in VM:
sudo update-initramfs -c -k 5.0.0

sudo update-grub
poweroff

1. git clean --dffv
2. cp config file from boot to linux
3. make olddefconfig
4. make prepare
5. make modules_prepare (requires libelf-dev, libelf-devel)
 update Kconfig
6. make -j 8 m=net/sched

5. make -j <no_of_cores>? 
6. update Kconfig 
7. 