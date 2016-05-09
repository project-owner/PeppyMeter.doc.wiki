The following commands should be executed in terminal to install PeppyMeter (assuming Raspbian OS):
```
> cd /home/pi
> mkdir PeppyMeter
> cd PeppyMeter
> git init
> git pull https://github.com/project-owner/PeppyMeter.git
```
Pygame library is the only dependency of PeppyMeter. This library is pre-installed on Raspbian OS. For any other platform it should be installed before running PeppyMeter. To check if Pygame is installed on your machine start Python interpreter and run the following command in the interpreter:
```
> import pygame
```
If you don't see any import exceptions that means that Pygame is installed on your machine. If you see exception you have to download and install Pygame from their web site: http://www.pygame.org/download.shtml

PeppyMeter was written using Python syntax of version 3. But the default Python version on Raspbian OS is 2.7. So if you just start Python from the command line then the version 2.7 will be in use. There is the symbolic link which points to version 2.7 - ```/usr/bin/python```. That link should point to version 3 instead. To re-link run the following command:
```
sudo ln -s -f /usr/bin/python3.4 /usr/bin/python
```

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/How It Works) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/Configuration)