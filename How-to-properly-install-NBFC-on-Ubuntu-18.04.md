During the installation process I encountered a lot of problems with incorrect
installation of individual components. This solution will allow you
to install NBFC correctly on Ubuntu 18.04.

### 1. Install mono
```
$ sudo apt install gnupg ca-certificates
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
$ echo "deb https://download.mono-project.com/repo/ubuntu stable-bionic main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list
$ sudo apt update
```


### 2. Clone repository anywhere
```
$ git clone https://github.com/hirschmann/nbfc.git
```

### 3. Manually download `nuget.exe` and paste to nbfc (latest stable):

[**NUGET**](https://www.nuget.org/downloads)

**and run**:
```
$ sudo mono nuget.exe restore
```

### 4. Edit `/nbfc/build.sh` script and REMOVE all lines except:

```
$ sudo nano build.sh

<---LEAVE THESE LINES--->

#!/bin/bash

# build solution
xbuild /t:Clean /p:Configuration=ReleaseLinux NoteBookFanControl.sln
xbuild /t:Build /p:Configuration=ReleaseLinux NoteBookFanControl.sln

popd 

```

### 5. Then run:

```
$ sudo sh build.sh
```

### 6. In `nbfc/Linux` run:

```
$ sudo sh nbfcservice.sh
```

### 7. Copy the files from `nbfc/Linux/bin/Release/` to `/opt/nbfc/`

```
$ sudo cp -rf nbfc/Linux/bin/Release/ /opt/nbfc/
```

### 8. Copy `nbfc/Linux/nbfc.service` and `nbfc/Linux/nbfc-sleep.service` into `/etc/systemd/system/`

```
$ sudo cp nbfc/Linux/nbfc.service /etc/systemd/system/
$ sudo cp nbfc/Linux/nbfc-sleep.service /etc/systemd/system/
```

### 9. To enable and start the service:

```
$ sudo systemctl enable nbfc --now
```

### 10. Check folder Config in `/opt/nbfc/Config` and choose file for your laptop

```
$ cd Config
$ ls
```

You may also be able to get this information by using the following command:

```
mono nbfc.exe config --list
```

### 11. Go back to `/opt/nbfc/`

```
$ mono nbfc.exe config --apply 'Your config'
```

**EG**:

```
$ mono nbfc.exe config --apply Asus\ ROG\ G751JL
```

> Note that the `nbfc.exe config` command expects the *name* of an available config, not the path to a file. Looking through the `Config` directory in step 11 is just a way to see the available configs.

### 12. Check it:

```
$ mono nbfc.exe status -a
```

### 13. **Buy me beer ;)**