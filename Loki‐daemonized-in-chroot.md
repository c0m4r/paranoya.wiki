For older systems, apart from docker or flatpak, you can use chroot to deploy Loki-daemonized.

## Chroot using Void Linux

In this example I use Void Linux as a "guest" OS. This was tested on Ubuntu 14, but should work for any distro.

First create a directory, in which we are going to deploy a chroot. Download Void rootfs and unpack it inside the directory, then mount /dev and proc, copy resolv.conf and chroot into the Linux Void.

```bash
mkdir -p /root/void
cd /root/void
wget https://repo-default.voidlinux.org/live/current/void-x86_64-ROOTFS-20230628.tar.xz
tar xvf void-x86_64-ROOTFS-20230628.tar.xz
rm void-x86_64-ROOTFS-20230628.tar.xz
mount -o bind /dev dev
mount -t proc none proc
cp /etc/resolv.conf etc/
chroot /root/void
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
mount -o bind /home /root/void/opt/Loki-daemonized/scan
chroot /root/void
```

Back in the chroot you should be able to scan the directory now

```bash
cd opt/Loki-daemonized
./loki.py --noprocscan --nolog --intense --force -p scan
```

## Chroot using Arch Linux

Get bootstrap tarball from one of the mirrors listed at https://archlinux.org/download/

```bash
mkdir /root/arch
cd /root/arch
wget https://mirror.digitalnova.at/archlinux/iso/2024.01.01/archlinux-bootstrap-2024.01.01-x86_64.tar.gz
tar xzf archlinux-bootstrap-2024.01.01-x86_64.tar.gz --numeric-owner
mount --bind /root/arch/root.x86_64 /root/arch/root.x86_64
cd /root/arch/root.x86_64
cp /etc/resolv.conf etc/
mount -o bind /dev dev
mount -t proc none proc
chroot /root/arch/root.x86_64
```

Inside chroot:

```bash
pacman-key --init
pacman-key --populate
pacman -Syyu --noconfirm
pacman -S bash gcc git python3 python-devtools python-pip --noconfirm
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
mount -o bind /home /root/arch/root.x86_64/opt/Loki-daemonized/scan
chroot /root/arch/root.x86_64
```

Back in the chroot you should be able to scan the directory now

```bash
cd opt/Loki-daemonized
./loki.py --noprocscan --nolog --intense --force -p scan
```