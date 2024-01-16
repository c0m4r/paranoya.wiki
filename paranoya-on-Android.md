## Installation

1. Install [F-Droid](https://f-droid.org/)
2. Install [Termux](https://termux.dev/) from [F-Droid store](https://f-droid.org/packages/com.termux/)
3. Upgrade Termux and install required packages
4. [Set up storage](https://wiki.termux.com/wiki/Termux-setup-storage)
5. Download and set up paranoya

For convenience you can just copy this set of commands and paste it into the terminal (hold your finger on terminal and hit paste).

```
pkg upgrade -y
pkg install -y python git
termux-setup-storage
git clone https://github.com/c0m4r/paranoya.git
cd paranoya
./deploy.sh
./paranoya.py --nolog --intense --force -p ./test
```

Make sure to keep `--force` as it won't work without it inside Termux.

On non-rooted devices your filesystem access is limited. You can only access some of the files, provided by ~/storage link inside Termux.

Make sure to point paranoya to directories or files directly behind it, followed by a trailing slash.

For example `-p ~/storage` won't work, but `-p ~/storage/shared/` will.

For example to scan downloads:

```
./paranoya.py --nolog --intense --force -p ~/storage/downloads/
```