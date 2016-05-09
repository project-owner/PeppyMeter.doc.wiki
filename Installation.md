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

[<<Previous](https://github.com/project-owner/PeppyMeter.doc/wiki/How It Works) | [Next>>](https://github.com/project-owner/PeppyMeter.doc/wiki/Configuration)