# Computer Setup 
1. For Jetson Xavier NX
2. For Jetson TX2
## For Jetson Xavier NX
### Getting Started With Jetson Xavier NX Developer Kit
HOW TO INSTALL: Go to the Nvidia website, [Getting Started With Jetson Xavier NX](https://developer.nvidia.com/embedded/learn/get-started-jetson-xavier-nx-devkit), Read through the instructions. The website explains everything better than I do, so read carefully and follow the instructions.
### Jetson Xavier NX - Run from SSD
Go to this [link](https://www.jetsonhacks.com/2020/05/29/jetson-xavier-nx-run-from-ssd/)
### Enabling Powerful Fan Setting
```
sudo apt install -y Python-pip Python3-pip
```
```
sudo -H pip install -U jetson-stats
```
reboot 

run the following command in the terminal
```
jtop
```
In page 5 CTRL:

on the keyboard press s and then press a
### Install Terminator
split horizontally, split vertically, etc, on terminal as one in a single window.
```
sudo apt install -y terminator
```
### Monitoring PC through Ethernet / Wifi with VNC viewer
Identify ethernet / wifi adapter 
```
ifconfig
```
```
sudo apt install -y nano
```
```
sudo nano /etc/network/interfaces
```
Delete all text and then copy the following code:
```
auto lo
iface lo inet loopback
auto eth0 //eth0 = Refers to ethernet adapter 
iface eth0 inet static
address 192.168.123.23 //refers to robot number, in this case robot 3, must be different for each robot
netmask 255.255.255.0 //default
```
### Enabling Desktop Sharing
Note : Desktop Sharing in Fresh installed Jetpack on Xavier NX is Crash, we need to solve that by following this [Link](http://vrzin.blogspot.com/2019/09/fix-desktop-sharing-setting-on-l4t.html)

1. Open the Activities overview and start typing Desktop Sharing.

2. After launching the utility, you can easily enable VNC server in Ubuntu by checking the boxes that says:
   * in Sharing section
     * Allow other users to view your desktop
     * Allow other users to control your desktop (Optional)
   * In Security section 
     * Disable You must confirm each access to this machine
     * Enable require the user to enter this password, to secure login access.
### Enabling Remote Access permission
1. Install dconf editor
   ```
   sudo apt install -y dconf-editor
   ```
2. Open the Activities overview and start typing Dconf editor.
   * When it opens, navigate to org -> gnome -> desktop -> remote-access, and uncheck the value of “require-encryption” in right.

reboot
### Configuring VNC viewer for client
A. Configuring IP Address

In this section, the PC settings that will monitor Jetson will be explained (Windows 10)

1. Go to start and start typing "Control Panel"

2. Go to Network and Internet

3. Go to Network and Sharing Center 

4. On the left side, click Change adapter setting

5. On Ethernet adapter device, right click and select Properties

6. Double click on internet protocol version 4 (tcp/ipv4) properties

7. Select Use the following ip address and fill some information on dialog:
   * IP Address: 192.168.123.112 //112 = unique number from 1 to 224, every client must be different number
   * Subnet mask: 255.255.255.0

B. Configure VNC Software client

1. Download and install [VNC Viewer Client Windows](https://www.realvnc.com/en/connect/download/viewer/windows/)
2. Run VNC Viewer
3. Click File -> New Connection, and fill some information on dialog:
   * VNC Server: 192.168.123.23 //Robot 3 
   * Click Ok 
   * If password is required, fill the password who have been create previously in desktop sharing configuration
### Dummy video driver for ubuntu
For set screen resolution without monitor in vnc viewer
run the following command in the terminal (Ctrl+Alt+T) one at a time:
```
sudo apt-get install xserver-xorg-core
```
```
sudo apt-get install xserver-xorg-video-dummy
```
```
sudo apt-get install --reinstall xserver-xorg-input-all
```
```
sudo nano /usr/share/X11/xorg.conf.d/xorg.conf
```
add following code:
```
Section "Module"
        
    Disable     "dri"
        SubSection  "extmod"
            Option  "omit xfree86-dga"
        EndSubSection
    EndSection

    Section "Device"
        Identifier  "Tegra0"
        Driver      "nvidia"
        Option      "AllowEmptyInitialConfiguration" "true"
    EndSection

    Section "Monitor"
       Identifier "DSI-0"
       Option    "Ignore"
    EndSection

    Section "Screen"
       Identifier    "Default Screen"
       Monitor        "Configured Monitor"
       Device        "Default Device"
       SubSection "Display"
           Depth    24
           Virtual 1280 720
       EndSubSection
    EndSection
```
# Getting the Code Release up and Running
## Installing Dependencies
After you install JetPack on Jetson Xavier NX and TX2, you need to install the dependencies: the software/libraries required to compile/run the RoboCup code.
***
run the following command in the terminal (Ctrl+Alt+T) one at a time:
```
sudo apt-get install libncurses5-dev screen
```
```
sudo apt-get install build-essential wget subversion cmake swig libreadline6-dev g++ lua5.1
```
## Download and install Boost library
```
mkdir Libraries_BarelangFC
```
```
cd Libraries_BarelangFC
```
Download the latest version of boost from [Here](https://www.boost.org/) (In this case boost_1_47_0.tar.gz).
Copy the archive onto the robot directory.
Make sure you are in the correct directory of the Robot (Libraries_BarelangFC)
```
tar -xvf boost_1_47_0.tar.gz
```
```
sudo mv boost_1_47_0 /usr/local/
```
```
cd /usr/local/include
```
```
sudo ln -s /usr/local/boost_1_47_0/boost boost 
```
```
cd -
```
## Downloading and Installing Lua Header Files/Dependencies
```
wget http://www.lua.org/ftp/lua-5.1.4.tar.gz
```
```
tar -xvf lua-5.1.4.tar.gz
```
```
cd lua-5.1.4
```
```
make clean
```
```
make linux
```
```
sudo make install
```
```
cd ..
```
```
sudo apt install git
```
```
sudo apt install luarocks
```
```
sudo luarocks install luasocket
```
## Install Open-Source Code
run the following command in the terminal (Ctrl+Alt+T) one at a time:
```
gitclone https://github.com/BarelangFC/BarelangFC-Setup.git
```
```
sudo apt-get install unzip
```
```
unzip UPennalizers-master.zip
```
```
cd UPennalizers-master
```
```
cd Lib
```
```
make clean
```
```
make setup_op
```
```
sudo rm /lib/udev/rules.d/95-upower-wup.rules
```
## Persistance USB
Note : In this section all robot sub controller must connected
run the following command in the terminal (Ctrl+Alt+T) one at a time:

Identify sub controller serial for each ttyUSB0 and ttyUSB1,  
```
udevadm info -a -n /dev/ttyUSB0 | grep '{serial}' | head -n1
```
```
udevadm info -a -n /dev/ttyUSB1 | grep '{serial}' | head -n1
```
```
cd /etc/udev/rules.d
```
```
sudo nano BarelangFC.rules
```
add following:
```
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="AH03PJVL", SYMLINK+="CM730"
SUBSYSTEM=="tty", ATTRS{serial}=="0000:00:14.0", SYMLINK+="strategyUSB"
```
```
sudo usermod -a -G dialout $USER
```
reboot
