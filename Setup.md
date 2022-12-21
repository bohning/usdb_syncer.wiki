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
apt install -y python3 libegl1 python3-venv ffmpeg
# clone project in wsl to avoid damaging symlinks
git clone ...
cd usdb_syncer

# Configure Git to ensure line endings in files you checkout are correct for Windows.
# For compatibility, line endings are converted to Unix style when you commit files.
git config --global core.autocrlf true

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

__Note:__ if not setting `core.autocrlf`, git will show all files changed with crlf instead of lf. For details see [docs.github - Global settings for line endings](https://docs.github.com/en/get-started/getting-started-with-git/configuring-git-to-handle-line-endings#global-settings-for-line-endings) and [sciVision - [Fix Git line endings on Windows + Cygwin or WSL](https://www.scivision.dev/git-line-endings-windows-cygwin-wsl/)](https://www.scivision.dev/git-line-endings-windows-cygwin-wsl/)