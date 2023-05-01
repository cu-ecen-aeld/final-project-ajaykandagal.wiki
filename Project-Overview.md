# Overview
To develop a Multiplayer Ping Pong Game that allows two players to connect and play the game running on two Raspberry Pi's using Joystick. Both players will have the game installed on their Raspberry Pi and the players can discover each other by broadcasting over UDP. Once discovered, TCP connection is established for more reliable service. Joystick will be used for controlling the gameplay. The UI of the game will be rendered using ncurses.

# Goals
* Develop a simple ping-pong game.
* Developing I2C driver for Joystick.
* Create a buildroot image with support for ncurses for rendering Game UI.
* Create a wrapper library that handles communication over TCP.

# Motivation
The motivation is to build a minimalistic buildroot image with support for ncurses for rendering UI on the terminal and boots within seconds and launches the game. The players should be able to find each other by broadcasting using UDP packets and once discoverd, the connection will be switched to TCP for more reliable communication. The players' gameplay will be synched by exchanging data over the TCP connection. An I2C driver which communicates with joystick will be used to control the pad movement.

In recent times, retro games have once again gained popularity. But most of the consoles for these games are single-player focused. This project will demonstrate how multiplayer capability can be brought to such games and make the experience more engaging.

# Block Diagram
![Block-Diagram](https://user-images.githubusercontent.com/112123073/230853944-8fcdb839-2d24-461c-917e-a1044cd57fab.jpg)

# Target Build System
The target build system is Buildroot.

# Hardware Platform
* Raspberry Pi boards 
* Joystick Controller with I2C interface

I will be buying Joystick controllers. I have received one Raspberry from the department and I will get another from the department as I make progress.

# Open Source Projects Used
* https://docs.kernel.org/i2c/writing-clients.html
* https://github.com/m-pilia/pong : Pong-Pong Game implemented with ncurses

# Previously Discussed Content
* Making custom kernel images with Buildroot (From Week 3 Lecture Videos and Assignment 4 onwards)
* Linux Driver Development (From Week 5 and 6 Lecture Videos and Assignment 7 onwards)

# New Content
* Creating Buildroot image for Raspberry
* Using UDP for discovery
* Using ncurses for displaying UI
* I2C driver implementation

# Shared Material
NA

# Source Code Organization
* Buildroot will be hosted at [link](https://github.com/ajaykandagal/final-project-ajaykandagal-buildroot)
* Applications code will be hosted in a repository at [link](https://github.com/cu-ecen-aeld/final-project-ajaykandagal)

# Group Overview
NA

# Schedule Page
The project can be found [here](https://github.com/users/ajaykandagal/projects/1)

# Future Work
* Broadcasting and discovery over UDP