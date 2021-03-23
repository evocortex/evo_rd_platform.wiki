After [flashing](https://github.com/evocortex/evo_rd_platform/wiki/Flashing-the-Device) the jetson tx2 device you may install the example code for your EvoRobot. There exist two methods for installation, automatic and manual installation.

### Automatic installation script
```
wget https://raw.githubusercontent.com/evocortex/evo_rd_platform/master/auto-install.sh
sudo chmod +x auto-install.sh
./auto-install.sh
```
If you received credentials for additional software for your device you may add them at the beginning of the script. **Make sure not to share your credentials - remove them right after installation.**

Automatic installation install actual dev version (master branch) - For installation of a specific release version please use manual installation method.


### Manual installation
See https://github.com/evocortex/evo_rd_platform/wiki/Manual-Installation