# Example: How to install NBFC on Ubuntu 18.04

During the installation process I encountered a lot of problems with incorrect
installation of individual components. This solution will allow you
to install NBFC correctly on Ubuntu 18.04.

### 1. Install mono

```bash
sudo apt install gnupg ca-certificates
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb https://download.mono-project.com/repo/ubuntu stable-bionic main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list
sudo apt update
```

### 2. Clone repository anywhere

```bash
git clone https://github.com/hirschmann/nbfc.git
```

### 3. Manually download `nuget.exe` and paste to nbfc (latest stable)

[**NUGET**](https://www.nuget.org/downloads)

**and run**:

```bash
sudo mono nuget.exe restore
```

### 4. Edit `/nbfc/build.sh` script and REMOVE all lines except

```bash
sudo nano build.sh

<---LEAVE THESE LINES--->

#!/bin/bash

# build solution
xbuild /t:Clean /p:Configuration=ReleaseLinux NoteBookFanControl.sln
xbuild /t:Build /p:Configuration=ReleaseLinux NoteBookFanControl.sln

popd
```

### 5. Run the edited build script

```bash
sudo sh build.sh
```

### 7. Copy the  build output files from `nbfc/Linux/bin/Release/` to `/opt/nbfc/`

```bash
sudo cp -rf nbfc/Linux/bin/Release/ /opt/nbfc/
```

### 8. Copy `nbfc/Linux/nbfc.service` and `nbfc/Linux/nbfc-sleep.service` into `/etc/systemd/system/`

```bash
sudo cp nbfc/Linux/nbfc.service /etc/systemd/system/
sudo cp nbfc/Linux/nbfc-sleep.service /etc/systemd/system/
```

### 9. Enable and start the service

```bash
sudo systemctl enable nbfc --now
```

### 10. Find a config for your notebook

You can either let NBFC recommend configs for you:

```bash
mono nbfc.exe config --recommend
```

Or get a list of all the configs and find one by yourself:

```bash
mono nbfc.exe config --list
```

If that doesn't work for some reason, you can instead check the NBFC Configs folder in and choose a file for your laptop:

```bash
cd /opt/nbfc/Configs
ls
```

### 11. Select a config

Go back to `/opt/nbfc/` and run:

```bash
mono nbfc.exe config --apply 'Your config'
```

**e.g.**:

```bash
mono nbfc.exe config --apply 'Asus ROG G751JL'
```

> Note that the `nbfc.exe config` command expects the *name* of an available config, not the path to a file. Looking through the `Config` directory in step 11 is just a way to see the available configs.

### 12. Check if NBFC is working properly

```bash
mono nbfc.exe status -a
```
