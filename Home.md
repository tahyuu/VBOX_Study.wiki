Welcome to the VBOX_Study wiki!

### Install VirtualBox guest additions on CentOS 7
有了增强包就可以看到共享目录了
select device-->安装增强包(光驱里面会多一个VBoxGuestAdditional.iso)
```
yum update
yum groupinstall "Development Tools"
yum install kernel-devel
yum install epel-release
yum install dkms
reboot
mkdir /mnt/VBoxLinuxAdditions
mount /dev/cdrom /mnt/VBoxLinuxAdditions
sh /mnt/VBoxLinuxAdditions/VBoxLinuxAdditions.run
```