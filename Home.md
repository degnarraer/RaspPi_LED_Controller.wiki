Welcome to the RaspPi_LED_Controller wiki!


# Things to install onto rasp pi for this code to run:
* sudo apt-get install libasound2-dev
* sudo apt-get install cmake

# Enabling i2s Microphone:
run the command
sudo nano /boot/firmware/config.txt
 
Uncomment: #dtparam=i2s=on
Comment out: dtparam=audio=on
add this line: dtoverlay=googlevoicehat-souncard
 
Next we need to add into the modules file the reference for the SOC chip on the Raspberry Pi 3 the handles the I2S
so execute

sudo nano /etc/modules

Now add on it own line the following
snd-bcm2835

reboot the rasp pi:
sudo reboot