## How to run/install

### Requirements

- Linux, Windows (8.1+), or macOS (12.0+)
  + 32-bit operating systems are not supported
- python 3.9+ (64-bit)
  + (Windows) `pythonnet` is not yet compatible with 3.10+, use 3.9 if you plan to install `pywebview`
- PyPI packages:
  + `requests`
  + (optional) `pywebview` for webview-based login
  + (optional) `setuptools` and `wheel` for setup/building

### Prerequisites

- To prevent problems with permissions during installation, please upgrade your `pip` by running `python -m pip install -U pip --user`.
- Install python3.9, setuptools, wheel, and requests

> **Tip:** You may need to replace `python` in the above command with `python3` on Linux/macOS.

### Directly from the repo 

#### Windows example

1. First install the Python language (3.9 minimal version required) as explained on
   the [official python website](https://www.python.org/downloads/windows/)
2. create a folder for storing the source files
3. open a command prompt or a terminal from this folder.
4. run the following commands:

```batchfile
git clone https://github.com/LaurentOngaro/UEVaultManager.git
cd UEVaultManager
pip install .
```

#### Ubuntu 20.04 example

NOT TESTED BUT SHOULD RUN FINE

Ubuntu 20.04's standard repositories include everything needed to install UEVaultManager:

````bash
sudo apt install python3 python3-requests python3-setuptools-git
git clone https://github.com/LaurentOngaro/UEVaultManager.git
cd UEVaultManager
pip install .
````

If the `UEVaultManager` executable is not available after installation, you may need to configure your `PATH` correctly. You can do this by running
the command:

```bash
echo 'export PATH=$PATH:~/.local/bin' >> ~/.profile && source ~/.profile
```

If the `UEVaultManager` executable is not available after installation, you may need to configure your `PATH` correctly.

### Direct installation (any)

#### Python Package on [pypi](https://pypi.org) (any)

**NOT DONE FOR NOW / TODO**

```bash
pip install UEVaultManager
```

> **Tip:** You may need to replace `python` in the above command with `python3` on Linux/macOS.

#### Windows Binaries from repos

**NOT DONE FOR NOW / TODO**

Download the `uevaultmanager` or `uevaultmanager.exe` binary
from [the latest release](https://github.com/LaurentOngaro/UEVaultManager/releases/latest)
and move it to somewhere in your `$PATH`/`%PATH%`. Don't forget to `chmod +x` it on Linux/macOS.

The Windows .exe and Linux/macOS executable were created with PyInstaller and will run standalone even without python being installed.
Note that on Linux glibc >= 2.25 is required, so older distributions such as Ubuntu 16.04 or Debian stretch will not work.
