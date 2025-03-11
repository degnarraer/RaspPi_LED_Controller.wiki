Welcome to the RaspPi_LED_Controller wiki!


# Things to install onto rasp pi for this code to run:
* sudo apt-get install libasound2-dev
* sudo apt-get install cmake

# Enabling i2s Microphone:
run the command
sudo nano /boot/firmware/config.txt
 
This starts the Nano text editor, opening the boot configuration file. 
Scroll through until you find the line below

#dtparam=i2s=on

The # makes the line a comment, so remove the # to activate the line.
Pressing Ctrl-O will write out the changes and Ctrl-X will leave the editor

add this line below:

dtoverlay=googlevoicehat-souncard
 
Next we need to add into the modules file the reference for the SOC chip on the Raspberry Pi 3 the handles the I2S
so execute

sudo nano /etc/modules

Now add on it own line the following
snd-bcm2835

reboot the rasp pi:
sudo reboot