# Install Code
For this project, we will want the code on the Raspberry Pi to automatically run at boot. This is necessary because in the case that the ForestPi is to shut off because it ran out of power due to a lack of sunlight (as it might do in the winter months), then it must turn back on and run when it finally has enough power to run later on. This is a feature not automatically supported by the Raspberry Pi so we must do this ourselves with some code. Additionally, the code that is ran for this project must be downloaded from the repository on this Github. This can be done by running the following command in the terminal:

1. git clone --bare https://github.com/SullyWG/ForestPi/blob/main
2. cd maincode.py
3. git push --mirror https://github.com/SullyWG/ForestPi/blob/main
4. cd
5. rm -rf main