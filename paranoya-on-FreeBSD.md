# paranoya on FreeBSD

## FreeBSD 14

```bash
whoami | grep root || echo "switch to root"
pkg install bash git python39 py39-pip
ln -s /usr/local/bin/python3.9 /usr/local/bin/python
ln -s /usr/local/bin/python3.9 /usr/local/bin/python3
mount > /etc/mtab
git clone https://github.com/c0m4r/paranoya.git
cd paranoya
./deploy.sh
./paranoya.py -p ./test
```

## Known issues

* process scan will output errors regarding /proc/\<pid\>/maps