# Install Code
For this project, we will want the code on the Raspberry Pi to automatically run at boot. This is necessary because in the case that the ForestPi is to shut off because it ran out of power due to a lack of sunlight (as it might do in the winter months), then it must turn back on and run when it finally has enough power to run later on. This is a feature not automatically supported by the Raspberry Pi so we must do this ourselves with some code. Additionally, the code that is ran for this project must be downloaded from the repository on this Github. This can be done by running the following command in the terminal:

1. wget https://raw.githubusercontent.com/SullyWG/ForestPi/main/ForestPi.py

At this point, the file will be downloaded and can be ran. To test it out, type in the command (python ForestPi.py). You should see a list of values and the associated Fire or No Fire value readings pop up. Every 2 seconds this value will update. Additionally, if you look at your website made using Apache, it should update with simply the words Fire or No Fire on it based on the MQ-2 Readings
## Setting up ForestPi.py to Autorun
Setting the ForestPi.py file to run on boot it a simple process and can be done with the following commands:

1. sudo crontab -e
2. If it asks for an editor to use, select the nano editor
3. Add the line at the bottom of the document @reboot python3 /home/pi/ForestPi.py
4. Press Ctrl+X and the Y(es) to save the document

Now the ForesPi script will run at start automatically, the last things we need to do now are create a container for the ForestPi and install it somewhere to check that it works.