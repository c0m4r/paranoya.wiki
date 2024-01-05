1. Install [F-Droid](https://f-droid.org/)
2. Install [Termux](https://termux.dev/) from [F-Droid store](https://f-droid.org/packages/com.termux/)
3. Upgrade Termux and install required packages

```
export DEBIAN_FRONTEND=noninteractive
pkg -y upgrade
pkg -y install python git
```

4. [Storage setup](https://wiki.termux.com/wiki/Termux-setup-storage)

```
termux-setup-storage
```

5. Download Loki

```
git clone https://github.com/c0m4r/Loki-daemonized.git
cd Loki-daemonized
python3 -m venv .
. bin/activate
pip3 install -r requirements.txt
./loki-upgrader.py --sigsonly --nolog
python3 loki.py --nolog --intense --force -p ./test
```

Make sure to keep `--force` as it won't work without it inside Termux.

On non-rooted devices your filesystem access is limited. You can only access some of the files, provided by ~/storage/* symlinks.

Make sure to point Loki to directories or files directly behind a symlink, followed by a trailing slash.

For example `-p ~/storage` won't work, but `-p ~/storage/shared/` will.

For example to scan downloads:

```
bin/python3 loki.py --nolog --intense --force -p ~/storage/downloads/
```