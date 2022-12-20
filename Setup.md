# macOS

# Linux

# Windows

## using WSL

[Latest WSL 2 updates support GUIs started from WSL](https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps). Make sure to to use WSL 2 and update to latest version. On Windows run

``` cmd
wsl --update
:: restart wsl
wsl --shutdown
```

then in WSL

``` bash
apt update
apt install -y python3 libegl1 python3-venv
# clone project in wsl to avoid damaging symlinks
git clone ...
cd usdb_syncer

# create virtual environment
python3 -m venv venv

# enter virtual environment (from here in venv)
source venv/bin/activate

# populate virtual environment with dependencies
pip install --upgrade pip
pip install -e '.[dev]'

# start GUI
usdb_syncer
```