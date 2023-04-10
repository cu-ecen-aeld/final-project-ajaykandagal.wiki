# Overview
To develop Multiplayer PingPong Game that allows two players to discover, connect and play the game running on two Raspberry Pi's using Joystick. Both the players will have Game installed on their Raspberry Pi, the players discover each other by broadcasting over UDP. Once discovered, a TCP connection will be established for more reliable service. A Joystick will be used for controlling the play. The UI of the game will be rendered using Linux Frame Buffer.

# Goals
* To create buildroot image with support for ncurses for rendering Game UI using Linux Frame buffer.
* Developing I2C driver for getting from Joystick.
* To create a wrapper library that handles communication over TCP.
* Develop a simple ping-pong game.

# Motivation
The motivation is to build a minimalistic buildroot image with UI capabilities, which boots within seconds and launches the application using UDP for broadcasting and TCP for more reliable communication. And developing an I2C driver for reading data from the joystick.

In recent times, the demand for retro games has increased. But most of these consoles are single-player focused. This project will demonstrate how multiplayer capability can be brought to such games and make the experience more engaging.

# Block Diagram
![Block-Diagram](https://user-images.githubusercontent.com/112123073/230853944-8fcdb839-2d24-461c-917e-a1044cd57fab.jpg)

# Target Build System
The target build system is Buildroot.

# Hardware Platform
* Two Raspberry Pi boards 
* Two Joystick Controller with I2C interface

I will be buying Joystick controllers. I have received one Raspberry from the department and the other one I will get from the department as I make progress.

# Open Source Projects Used
* https://docs.kernel.org/i2c/writing-clients.html
* https://github.com/m-pilia/pong : Pong-Pong Game implemented with ncurses

# Previously Discussed Content
* Making custom kernel images with Buildroot (From Week 3 Lecture Videos and Assignment 4 onwards)
* Linux Driver Development (From Week 5 and 6 Lecture Videos and Assignment 7 onwards)

# New Content
* Creating Buildroot image for Raspberry
* Using UDP for discovery
* Using Frame buffer for displaying UI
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