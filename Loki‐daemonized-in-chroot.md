For older systems, which can't handle modern tools, you can use chroot to deploy Loki-daemonized.

* [Chroot using Void Linux rootfs](#Chroot-using-Void-Linux-rootfs)
* [Chroot using Arch Linux bootstrap](#Chroot-using-Arch-Linux-bootstrap)

## Chroot using Void Linux rootfs

In this example I use Void Linux as a "guest" OS. This was tested on Ubuntu 14, but should work for any distro.

First create a directory, in which we are going to deploy a chroot. Download Void rootfs and unpack it inside the directory, then mount /dev and proc, copy resolv.conf and chroot into the Linux Void.

```bash
mkdir void
cd void
wget https://repo-default.voidlinux.org/live/current/void-x86_64-ROOTFS-20230628.tar.xz
tar xvf void-x86_64-ROOTFS-20230628.tar.xz
rm void-x86_64-ROOTFS-20230628.tar.xz
sudo mount -o bind /dev dev
sudo mount -t proc none proc
cp /etc/resolv.conf etc/
cd ..
sudo chroot void
```

Inside chroot continue the installation as follows:

```bash
xbps-install -Suy xbps
xbps-install -Suy
xbps-install -Suy bash curl git python3 python3-devel python3-pip openssl-devel gcc wget
xbps-reconfigure -fa
cd /opt
git clone https://github.com/c0m4r/Loki-daemonized.git
cd Loki-daemonized
./deploy.sh
./loki.py --nolog --intense --force -p ./test # just to test if it works
mkdir scan
exit
```

Now mount a directory you want to scan, f.e. a /home directory.

```bash
sudo mount -o bind /home void/opt/Loki-daemonized/scan
sudo chroot void
```

Back in the chroot you should be able to scan the directory now

```bash
cd opt/Loki-daemonized
./loki.py --noprocscan --nolog --intense --force -p scan
exit
```

Cleanup:

```bash
sudo umount void/opt/Loki-daemonized/scan
sudo umount -l void/dev
sudo umount -l void/proc
rm -d void/dev && rm -d void/proc && sudo rm -rv void
```

## Chroot using Arch Linux bootstrap

Get bootstrap tarball from one of the mirrors listed at https://archlinux.org/download/

```bash
mkdir arch
cd arch
wget https://geo.mirror.pkgbuild.com/iso/2024.01.01/archlinux-bootstrap-x86_64.tar.gz
tar -xzf archlinux-bootstrap-x86_64.tar.gz --numeric-owner
rm archlinux-bootstrap-x86_64.tar.gz
sudo mount --bind root.x86_64 root.x86_64
cp /etc/resolv.conf root.x86_64/etc/
sudo mount -o bind /dev root.x86_64/dev
sudo mount -t proc none root.x86_64/proc
sudo chroot root.x86_64
```

Inside chroot:

```bash
pacman-key --init
pacman-key --populate
echo 'Server = https://geo.mirror.pkgbuild.com/$repo/os/$arch' > /etc/pacman.d/mirrorlist
echo 'Server = http://mirror.rackspace.com/archlinux/$repo/os/$arch' >> /etc/pacman.d/mirrorlist
echo 'Server = https://mirror.rackspace.com/archlinux/$repo/os/$arch' >> /etc/pacman.d/mirrorlist
pacman -Syyu --noconfirm
pacman -S bash gcc git python3 python-devtools python-pip --noconfirm
cd /opt
git clone https://github.com/c0m4r/Loki-daemonized.git
cd Loki-daemonized
./deploy.sh
./loki.py -p ./test
mkdir scan
exit
```

Now mount a directory you want to scan, f.e. a /home directory.

```bash
sudo mount -o bind /home root.x86_64/opt/Loki-daemonized/scan
sudo chroot root.x86_64
```

Back in the chroot you should be able to scan the directory now

```bash
cd opt/Loki-daemonized
./loki.py -p scan
```

Cleanup:

```bash
sudo umount root.x86_64/opt/Loki-daemonized/scan
sudo umount -l root.x86_64/dev
sudo umount -l root.x86_64/proc
sudo umount root.x86_64
rm -d root.x86_64/dev && rm -d root.x86_64/proc && sudo rm -rv root.x86_64
```