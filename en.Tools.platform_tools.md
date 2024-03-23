> [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) is a component for the Android SDK. It includes tools that interface with the Android platform, primarily `adb` and `fastboot`.

### Installation

#### on Windows

- with [Scoop](https://scoop.sh/)

    Open `PowerShell` and execute the following commands
```pwsh
# note that the text behind the # symbols are just comments, you don't need to type them

# install Scoop
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression

# install platform-tools
scoop install adb
```

- manually

    to be added

#### on Linux

refer to your distro's package manager, here only lists the most widely used ones

- Debian and its derivatives (Ubuntu, Linux Mint, Kali Linux, etc)

```bash
sudo apt update
sudo apt install android-tools-adb android-tools-fastboot
```

- Arch Linux and its derivatives (Manjaro, EndeavourOS, Parabola, etc)

```bash
sudo pacman -Syu
sudo pacman -S android-tools
```
