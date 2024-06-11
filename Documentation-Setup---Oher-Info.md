Start: 

##### Install nvm because With this tool you can utilize any version of node, side by side on the same machine. Allows for upgrade from node 10.19 which is deprecated on ubuntu. 


Sudo apt install curl 


curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash



##### Source the shell script to get nvm command working


source ~/.nvm/nvm.sh


nvm install 22.2.0


nvm use 22.2.0



#####    - Once you have created a react app -

npm install express mongoose cors



####     - How to setup kmz to kml shell file: 


sudo nano /etc/systemd/system/kmz_to_kml.service


--------
in the nano file write: 

[Unit]
Description=Convert KMZ to KML

[Service]
ExecStart=absolute/path/to/convert_kmz_to_kml.sh
Restart=always
User=your-username
WorkingDirectory=absolute/path/to/your/working/directory

[Install]
WantedBy=multi-user.target



run these commands to start the daemon:

sudo systemctl daemon-reload
sudo systemctl enable kmz_to_kml
sudo systemctl start kmz_to_kml


