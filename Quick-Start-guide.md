The installation is pretty straightforward. 

Just execute this script: 
```
sudo apt-get install git nodejs wiringPi

git clone https://github.com/TheMegaTB/smartHome.git
cd smartHome

./install.sh    # NOTE: This requires GNU sed which is only preinstalled on linux!

node lib/smartHome.js
```