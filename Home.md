Welcome to the RaspPi_LED_Controller wiki!


# **Step 1:** Things to install onto rasp pi for this code to run
**Instructions:** Run each of these commands to install required components:
* sudo apt install git
* sudo apt-get install libasound2-dev
* sudo apt-get install nginx
* sudo apt-get install npm
* sudo apt-get install nodejs

# **Step 2:** Things to install using npm:
**Instructions:** Run each of these commands to install required components:
* npm install --save-dev typescript
* npm install antd
* npm install chart.js react-chartjs-2
* npm install react react-dom
* npm install --save-dev @vitejs/plugin-react
8 npm install --save-dev @types/node


# **Step 3:** Starting the web server
**Instructions:** Run each of these commands to configure the web server to run at startup:
* sudo systemctl start nginx
* sudo systemctl enable nginx


# Step 4: Enabling i2s Microphone:
* run the command
   * Navigate to /boot/firmware/
   * run command sudo nano /boot/firmware/config.txt
* Make these changes:
   1. Uncomment: #dtparam=i2s=on
   1. Comment out: dtparam=audio=on
   1. add this line: dtoverlay=googlevoicehat-soundcard
 
Next we need to add into the modules file the reference for the SOC chip on the Raspberry Pi 3 the handles the I2S
so execute

sudo nano /etc/modules

Now add on it own line the following
snd-bcm2835

reboot the rasp pi:
sudo reboot