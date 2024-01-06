For older systems, apart from docker, you can use chroot to deploy Loki-daemonized.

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
xbps-install -Suy bash curl git python3 python3-devel python3-pip python3-virtualenv openssl-devel gcc wget
xbps-reconfigure -fa
cd /opt
git clone https://github.com/c0m4r/Loki-daemonized.git
cd Loki-daemonized
python3 -m venv .
. bin/activate
bin/pip3 install --upgrade pip setuptools wheel
bin/pip3 install -r requirements.txt
bin/python3 ./loki-upgrader.py --sigsonly --nolog
bin/python3 loki.py --noprocscan --nolog --intense --force -p ./test # just to test if it works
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
. bin/activate
bin/python3 loki.py --noprocscan --nolog --intense --force -p scan
```