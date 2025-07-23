Welcome to the RaspPi_LED_Controller wiki!

# Setting up a Linux Machine
## **Step 1:** Things to install onto a linux machine or virtual machine to cross platform develop for pi:
* **Instruction:** Run each of these commands to install required components
  * sudo apt install git
  * sudo apt-get install npm
  * sudo apt-get install nodejs
  * sudo apt-get install libboost-all-dev
  * sudo apt install libfmt-dev
* **Instructions:** Run each of these commands to install required components:
  * npm install --save-dev typescript
  * npm install antd
  * npm install chart.js react-chartjs-2
  * npm install react react-dom
  * npm install --save-dev @vitejs/plugin-react
  * npm install --save-dev @types/node
  * npm install -D vite-plugin-svgr

# Setting up the Rasp Pi
## **Step 1:** Things to install onto rasp pi for this code to run
**Instructions:** Run each of these commands to install required components:
* sudo apt-get install libasound2-dev
* sudo apt-get install nginx

## **Step 2:** Starting the web server
**Instructions:** Run each of these commands to configure the web server to run at startup:
* sudo systemctl start nginx
* sudo systemctl enable nginx

# Step 3: Enabling i2s Microphone:
* run the command
   * Navigate to /boot/firmware/
   * run command sudo nano /boot/firmware/config.txt
* Make these changes:
   1. Uncomment: #dtparam=i2s=on
   1. Comment out: dtparam=audio=on
   1. add this line: dtoverlay=googlevoicehat-soundcard
* Next we need to add into the modules file the reference for the SOC chip on the Raspberry Pi 3 the handles the I2S.
* So execute:
   * sudo nano /etc/modules
   * Now add on it own line the following
      * snd-bcm2835
   * reboot the rasp pi:
      * sudo reboot

# This doesn't work:
## Setup Cross Compile on Linux PC to Have Rasp Pi Root File System: mkdir -p ~/raspi-sysroot
**NOTE** This should be done after installing all of the required software onto the Rasp Pi. You can also do this regularly if you update any packages on the PI.
* On your Linux VM (your dev machine), run:
   * mkdir -p ~/raspi-sysroot
   * .rsync -avz --delete --safe-links [USER]@[RASP PI IP ADDRESS]:/ ~/raspi-sysroot/ --exclude /proc --exclude /dev --exclude /sys --exclude /tmp --exclude /run --exclude /mnt --exclude /media --exclude /lost+found


