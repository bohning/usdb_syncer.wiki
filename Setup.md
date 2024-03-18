# macOS

# Linux

## Ubuntu 22.04.4 LTS
This version of Ubuntu requires python3.11 to be installed, and some other dependencies. One way to install python3.11 is to use the deadsnakes repo
``` bash
sudo add-apt-repository ppa:deadsnakes/ppa
```
then install python3.11
``` bash
sudo apt-get install python3.11
sudo apt-get install python3.11-venv
sudo apt-get install python3.11-dev
```
then pip
``` bash
sudo apt install python3-pip
```
and then pipenv
``` bash
pip install --user pipenv
```
which will warn you you'll need to update the PATH, so do that
``` bash
echo 'export PATH="${HOME}/.local/bin:$PATH"' >> ~/.bashrc
```
Here are the other dependencies needed, plus setup
``` bash
sudo apt-get install libdbus-1-dev
pkg-config --cflags --libs dbus-1
sudo apt-get install libglib2.0
sudo apt-get install ffmpeg
```
Now clone this project, and change to the usdb_syncer directory that was created. The assumption here is that you already have git installed
``` bash
git clone https://github.com/bohning/usdb_syncer.git
```
Time to sync up
``` bash
pipenv sync --dev
```
then start the shell
``` bash
pipenv shell
```
to start the syncer, use
``` bash
usdb_syncer
```
and when you are done, simply exit the shell with
``` bash
exit
```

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

Fixing broken intellisense in VSCode on Windows, because `venv` cannot be added (as it has no `python.exe`, but a `python` executable from ubuntu) by cloning the project in a different directory on windows, creating the virtual environment just for linking to this environment in the actual project. So on windows above `usdb_syncer` directory

``` cmd
mkdir usdb_syncer_win
cd usdb_syncer_win
git clone {{URL}} .

:: Your Python installation may instead be available under `py` or `python`.
py -3.10 -m venv venv

:: enter venv
:: In Windows PowerShell run this instead: `.\venv\Scripts\Activate.ps1`
.\venv\scripts\activate.bat

pip install --upgrade pip

:: Note: in windows cmd the single quotes raise an error
pip install -e .[dev]
```

Then:

- open VSCode in original `usdb_syncer` directory,
- press `CTRL + SHIFT + P`,
- enter `Python: Select Interpreter`
- select `Find...`
- choose `\path\to\usdb_syncer_win\venv\Scripts\python.exe`

Intellisense should work now

__Note:__ Unfortunately, bear in mind that adding python packages has to happen in both `venv`s to keep intellisense faultless __!!__