# Loki‐daemonized on Android

## Installation

1. Install [F-Droid](https://f-droid.org/)
2. Install [Termux](https://termux.dev/) from [F-Droid store](https://f-droid.org/packages/com.termux/)
3. Upgrade Termux and install required packages
4. [Set up storage](https://wiki.termux.com/wiki/Termux-setup-storage)
5. Download and set up Loki

For convenience you can just copy this set of commands and paste it into the terminal (hold your finger on terminal and hit paste).

```
pkg upgrade -y
pkg install -y python git
termux-setup-storage
git clone https://github.com/c0m4r/Loki-daemonized.git
cd Loki-daemonized
python3 -m venv .
. bin/activate
pip3 install --upgrade pip setuptools wheel
pip3 install -r requirements.txt
./upgrader.py --sigsonly
python3 loki.py --nolog --intense --force -p ./test
deactivate
```

Make sure to keep `--force` as it won't work without it inside Termux.

On non-rooted devices your filesystem access is limited. You can only access some of the files, provided by ~/storage link inside Termux.

Make sure to point Loki to directories or files directly behind it, followed by a trailing slash.

For example `-p ~/storage` won't work, but `-p ~/storage/shared/` will.

For example to scan downloads:

```
bin/python3 loki.py --nolog --intense --force -p ~/storage/downloads/
```

## Screenshots

<div align="center">

![image](https://github.com/c0m4r/Loki-daemonized/assets/6292788/6ab5ad33-5cb9-41c3-bd96-61c79ac5be67) ![image](https://github.com/c0m4r/Loki-daemonized/assets/6292788/82a4ae19-a8ef-4a3f-95b4-c5b100857c4f)

</div>