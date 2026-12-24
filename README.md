# Xojo-4538-Load-Cell-10-Kg-I2C
An I2C 4538 communication with a 10 kilogram Load Cell using Xojo programming language. 

Uses a 10 Kg maximum mass on a Raspberry Pi. This also uses the lgpio library and Eugene's lgpio wrapper. The lgpio wrapper is free and the latest version can be downloaded at: 
[Github lgpio free library](https://github.com/eugenedakin/lgpio-GPIO)

Below is an example of the program reading a load cell with a weight. The weight measurement can be static (measures once per button click) or live (reads 3 times per second). At first, I added a 500 gram weight, then added an additional 100 gram weight for a total of 600 grams.

![](https://github.com/eugenedakin/Xojo-4538-Load-Cell-10-Kg-I2C/blob/main/NAU7802LoadCell.gif)


Here is a picture of the wiring diagram:

![](https://github.com/eugenedakin/Xojo-4538-Load-Cell-10-Kg-I2C/blob/main/4538WiringDiagram.png)

The lgpio library can be installed Raspberry Pi OS (24 Dec 2026) and instructions are available at https://github.com/joan2937/lg (updated 2024)

Install instructions are:

1. install Raspberry Pi OS (64-bit)
2. Open a terminal and type the following commands:
3. sudo apt install swig python3-dev
4. sudo apt install python3-setuptools
5. sudo apt install libunwind8
6. wget https://github.com/joan2937/lg/archive/master.zip
7. unzip master.zip
8. cd lg-master
9. make
10. sudo make install
11. Place a small resistor and LED on GPIO pin #26
12. create a Blink example program and copy the program and libraries to the RaspberryPi Desktop (make a 64-bit version)
13. give the executable permission to run with something like: 'sudo chmod +x Blink'
14. run the program with something like: 'sudo ./Blink'
