## Table of Contents
1. [Installing Matrix Software](#Installing-Matrix-Software)
2. [Installing ODAS](#Installing-ODAS)
3. [Installing Recording System](#Installing-Recording-System)
   * [Rclone](#Rclone)
   * [NTP Service](#NTP-Service)
   * [System Install](#System-Install)
4. [Other Useful Links](#Other-Useful-Links)

<sup>All Matrix and ODAS installation instructions are credited to IntRoLab and Matrix Lab. Reference: [Direction of Arrival for MATRIX Voice/Creator Using ODAS](https://www.hackster.io/matrix-labs/direction-of-arrival-for-matrix-voice-creator-using-odas-b7a15b) </sup>

---
All programs are running on `Raspbian GNU/Linux 9 (stretch)`.
Note: Use this URL to download the Raspbian 9 OS. This is to make sure that the Raspbian Pi could connect to an enterprise network:
https://downloads.raspberrypi.org/raspbian/images/raspbian-2019-06-24/2019-06-20-raspbian-buster.zip (need to be double-checked)

### Installing Matrix Software

Add Repository & Key

```
curl https://apt.matrix.one/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.matrix.one/raspbian $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/matrixlabs.list
```
Update Packages & Install
```
sudo apt-get update -y
sudo apt-get upgrade -y
```
Install MATRIX Dependancies (one at a time)
```
sudo apt install matrixio-creator-init -y
sudo apt install libmatrixio-creator-hal -y
sudo apt install libmatrixio-creator-hal-dev -y
```
Reboot Your Device
```
sudo reboot
```
Install MATRIX Kernel Modules
```
sudo apt install matrixio-kernel-modules -y
```
Reboot Once More
```
sudo reboot
```
---
### Installing ODAS
Install Required Dependancies (one at a time)
```
sudo apt-get install g++ git cmake -y
sudo apt-get install libfftw3-dev -y
sudo apt-get install libconfig-dev -y
sudo apt-get install libasound2-dev -y
sudo apt install libjson-c-dev -y
```
Clone & Build Our ODAS Repository
```
cd ~/
git clone https://github.com/yihanhu97/odas.git
cd odas
git checkout record
mkdir build
cd build
cmake ..
make
```
This branch of ODAS recorded data from **all eight microphones** and writes them into raw files that can be decoded into eight channel recordings on Audacity. 

---
### Installing Recording System
#### Rclone
Install Rclone 
```
curl -L https://raw.github.com/pageauc/rclone4pi/master/rclone-install.sh | bash
```
#### NTP Service
Install NTPD and Connect to UCSD NTP server
```
sudo apt-get install ntp -y
sudo systemctl stop systemd-timesyncd
sudo systemctl disable systemd-timesyncd
​sudo /etc/init.d/ntp stop
sudo /etc/init.d/ntp start
```
Edit NTP Configuration File
```
sudo nano /etc/ntp.conf
```
Add the Following Line to the File
```
# pool.ntp.org maps to more than 300 low-stratum NTP servers.
# Your server will pick a different set every time it starts up.
# *** Please consider joining the pool! ***
# *** ***
server ntp.ucsd.edu
```
Restart NTP Service
```
sudo /etc/init.d/ntp restart
```
<sup>Reference: [NTP Client and Server on RaspBerry Pi](http://raspberrypi.tomasgreno.cz/ntp-client-and-server.html) </sup>

#### System Install
Clone & Build Recording System Made Specifically for the Lab
```
cd ~/odas
git clone https://github.com/soundmapping/localization.git
cd localization
git checkout array
```
Run the Python Script to Install and Provide a Device Number
```
python3 build.py
```

---
## Other Useful Links
### Raspberry Pi Setup
1. Head to section 7 for enterprise WiFi setup. [Raspberry Pi Setup Tutorial](https://mrswirlyeyes.com/tutorials/raspberry_pi_setup)
2. In the case Raspberry Pi could not connect to an Enterprise Network, refer to [luixnr's post](https://www.raspberrypi.org/forums/viewtopic.php?t=284526) on how to replace the wpa_supplicant Driver. To summarize, insert the following code at the end of `/etc/dhcpcd.conf` :
```
interface wlan0
env ifwireless=1
env wpa_supplicant_driver=wext
```
### Debugging Tips
To make sure that the Matrix Creator Hardware is working well, run the [FPGA test](https://community.matrix.one/t/matrix-creator-voice-hardware-test/1310)