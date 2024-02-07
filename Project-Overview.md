# Overview
To develop a Multiplayer Ping Pong Game that allows two players to launch the game on a Linux terminal, connect and play with each other either using Joystick or Keyboard. Players can install the game on Raspberry Pi or any Linux distribution. To play the game, the players need to be on the same Wi-Fi network. TCP socket communication will be used to sync the game variables such as ball position, paddle positions, and scores. On Raspberry Pi, joystick support will be provided for controlling the paddle. The UI of the game will be rendered on the terminal using ncurses.

# Goals
* Developing a simple ping-pong game
* Developing I2C driver for Joystick
* Create a wrapper library that handles communication over TCP
* Create a buildroot image with support for ncurses for rendering Game UI and Wi-Fi connectivity

# Motivation
Build a minimalistic buildroot image with support for ncurses for rendering Game UI on the terminal, support for Wi-Fi connectivity for exchanging game data, and an I2C driver for ADS1115 module which is interfaced with the joystick which generates events to control the paddle movement.

In recent times, retro games have gained popularity. But most of the consoles for these games are single-player focused. This project demonstrates how multiplayer capability can be brought to such games and make the experience more engaging.

# Block Diagram
![multiplayer_pp](https://github.com/cu-ecen-aeld/final-project-ajaykandagal/assets/112123073/307cdb28-d98d-42bb-9034-33a275227e9b)

# Target Build System
The target build system is Buildroot

# Hardware Platform
* Raspberry Pi 3
* ADS1115 Module interfaced with Joystick

# Open Source Projects Used
* https://embetronicx.com/tutorials/linux/device-drivers/i2c-bus-driver-dummy-linux-device-driver-using-raspberry-pi/ : Example code of I2C driver implementation
* https://github.com/vicentebolea/Pong-curses : Pong-Pong Game implemented with ncurses

# Previously Discussed Content
* Making custom kernel images with Buildroot (From Week 3 Lecture Videos and Assignment 4 onwards)
* Linux Driver Development (From Week 5, 6 Lecture Videos and Assignment 7 onwards)
* Threads and Socket Communication (From Week 3, 4 Lecture Videos and Assignment 5 onwards)

# New Content
* Creating Buildroot image for Raspberry
* Using ncurses for displaying Game UI
* I2C driver implementation

# Shared Material
* https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#table-of-contents : For adding I2C support in Buildroot
* https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Wifi-Configuration :  For adding Wi-Fi support in Buildrrot

# Source Code Organization
* Buildroot will be hosted at [link](https://github.com/ajaykandagal/final-project-ajaykandagal-buildroot)
* Applications code will be hosted at [link](https://github.com/cu-ecen-aeld/final-project-ajaykandagal)

# Schedule Page
The project can be found [here](https://github.com/users/ajaykandagal/projects/1)

# Future Work
* Broadcasting and discovery over UDP