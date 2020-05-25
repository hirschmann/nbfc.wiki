## Windows

1. Run the NBFC installer
1. Start _NoteBook FanControl.exe_ (by default located in `C:\Program Files (x86)\NoteBook FanControl`)
1. Select a config. As soon as you hit the apply button, NBFC should take control over your notebook’s fans.

There is no additional configuration required. The NBFC service will start automatically.
If you want to adjust the selected config according to your needs, edit it in the Config Editor.
The various settings are explained here: [[Structure of a NBFC config file]]

## Linux

1. After you have built NBFC (see [[How to build NBFC|How-to-build-NBFC#build-on-linux]]), copy the files from `nbfc/Linux/bin/Release/` to `/opt/nbfc/`
1. To install the NBFC service, copy `nbfc/Linux/nbfc.service` and `nbfc/Linux/nbfc-sleep.service` into `/etc/systemd/system/`
1. To enable and start the service, open a terminal and type `systemctl enable nbfc --now`
1. _(optional)_ Copy `nbfc/Linux/nbfc` into `/opt/nbfc/bin/` and  Add `/opt/nbfc/bin` to PATH, so you can call `nbfc` from anywhere. (Please use quotes if your command has more than one word arguments. ex: `nbfc 'set -a'` )
1. Select a config: `nbfc config --apply "name of a config file without extension"`. Config files location: `/opt/nbfc/Configs`

```bash
sudo apt install git
git clone --depth 1 https://github.com/hirschmann/nbfc.git ~/Downloads/nbfc
# Build NBFC
sudo mkdir /opt/nbfc
sudo cp -r ~/Downloads/nbfc/Linux/bin/Release /opt/nbfc/
sudo cp ~/Downloads/nbfc/Linux/{nbfc.service,nbfc-sleep.service} /etc/systemd/system/
sudo systemctl enable nbfc --now
cd /opt/nbfc
mono nbfc.exe config --apply "Config file name without extension"
mono nbfc.exe start
mono nbfc.exe status --all
```

The NBFC service will start automatically. You can use the [[NBFC CLI (nbfc.exe)|Command line interface]] to control it.  
If you want to completely disable the service, this article will be a good read: [systemd: Using units](https://wiki.archlinux.org/index.php/systemd#Using_units).

### For Secure Boot users
NBFC normally uses `/dev/port`, which is not available with Secure Boot enabled. The current solutions to workaround this are:
- Disabling Secure Boot.  
You can do this at boot, by switching a parameter in the BIOS, depending on your computer.  

- Enabling `ec_sys`.
You can enable a kernel module which NBFC can use, by running these commands:
```sh
sudo sh -c "echo ec_sys >> /etc/modules-load.d/ec_sys.conf"
sudo sh -c "echo 'options ec_sys write_support=1' >> /etc/modprobe.d/ec_sys-write-support.conf"
sudo systemctl restart systemd-modules-load.service
```