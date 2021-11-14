### Install Raspberry Pi
# use rasperry pi imageer - latest - 32 bit is ok for now
full desktop + recoommended software

# boot up, popup window about settings
# you don't need to setup wifi if it's plugged into the network
set to use unitied states settings
# you don't need to update software here
# reboot later

# preferences > Rasperry Pi Config
change hostname
Interfaces, enable ssh, vnc, spi, i2c, serial port
I'd also install VS Code and 4k wall papers

# now update software
sudo apt-get update

sudo apt-get upgrade

sudo apt-get autoremove

# finally, reboot
sudo reboot

## After reboot, install teamviewer
# basically stolen from https://vitux.com/how-to-install-teamviewer-on-ubuntu/
cd /tmp

wget https://download.teamviewer.com/download/linux/signature/TeamViewer2017.asc

sudo apt-key add TeamViewer2017.asc 

sudo sh -c 'echo "deb http://linux.teamviewer.com/deb stable main" >> /etc/apt/sources.list.d/teamviewer.list'

sudo apt update

sudo apt install teamviewer

## if it asks to keep current version or update - update (which I think it "Y")
# Now teamviewer is a program you can start via Menu > Internet > TeamViewer
start teamviewer
accept license
# new icon appears in upper right corner
more about how to use teamviewer when we need to use it (if at all)

## Now, let's install are more current arduino ide that the rpi default
# oh, it turns out that arduino is back in debian apt
apt search arduino
# oh looky there... version 2!
sudo apt install arduino

# and for good taste and a refreshing mouth-feel, reboot
sudo reboot

