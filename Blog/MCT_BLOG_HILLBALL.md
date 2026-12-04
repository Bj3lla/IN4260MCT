# Hillball
As our project for the course of IN4260MCT we were tasked with creating a product in collaboration with [SiFi labs](https://sifilabs.com/) using their products as an inspiration. We quickly came to an agreement that all of us wanted to try making a game, and after a round of crazy 8 we landed upon an endless runner which focuses on keeping momentum to get as far as possible. After a week we had our hands on the SiFi bands and got to figuring out how the player should interact with our game. We decided to use the Inertial Measurement Unit (IMU) as the controller for our game, and the photoplethysmogram (PPG) sensors to alter the soundtrack in a dynamic way.  

## Our controller - SiFi BioPoint

We decided on focusing on the SiFi Biopoint sensor as the intended unit to be used for our game. The SiFi Band has better gesture recognition and in many ways more robust then the biopoint, but anything made for the biopoint can be run using the band, while the opposite isn't always true. We also had access to two of each device so using the BioPoint made it easier for everyone to be able to test the game at any time. Even though the BioPoint might be slightly less robust than the SiFi Band there are still plenty of sensors to use! In addition to the two previously specified one can also get the following: ECG, EMG, EDA and skin temperature, so there was plenty of data to choose from.
![Picture of the biopoint](img/BioPointRender.png)
## Our engine - Godot

Having decided that we wanted to try making a game, we naturally had to find a platform for us to use to develop it. There are many to choose from, but we wanted something that had an actual physics engine, and being nerds we like anything open source. Since two of the team members had at least some experience with [Godot](https://godotengine.org/de/) we ended up selecting it as our engine for the game.
![Godot Engine Logo](img/GodotLogo.png)
## The Data Flow

After having chosen our controller and a suitable engine for the project we had to figure out how to get from one to another. The SiFi BioPoint is well documented and thanks to the [python wrapper](https://docs.sifilabs.com/python/examples/) getting the readings from our desired sensors was simply a matter of a few lines of code in python, but figuring out a smart way to transmit the data to godot was something else. Using [SiFi Bridge](https://docs.sifilabs.com/cli/) (the CLI alternative) one can easily output the data in many ways (CSV, LSL, TCP, or custom handlers), but we wanted to do some pre-processing in python using external libraries, so instead we ended up sending [UDP](https://de.wikipedia.org/wiki/User_Datagram_Protocol) packets from python. In Godot we creat a socket and bind it to a predefined socket. All packets are then sent with a label defining what they carry, and based on this label they get unpacked and sent to the correct modules in Godot. This solution worked nicely, and since we don't do much heavy processing in python it's relatively low latency.


## Screenshots example

![Screenshot of the game](img/HillBall_Gameplay.png)

The game world is built from infinitely generated hills with varying heights. The player controlls a ball, which can be either rigid or squishy. On the bottom left an indicator of the wrist rotation and the boost bar can be seen. Additionally one can see the upwards/downwards rotation of the hand on the bottom right.


## Video Example (Gameplay)
> Unfortunately this has no sound as i had to make it a gif for the blogpost but believe us: there is music!

The indicators on the top show the timer and the already travelled distance.

![A Gif of the gameplay](img/short%20gamplay%20hillball.gif)

## Gameplay
The game is played with the SiFi BioPoint worn on one wrist. As can be seen in the video example, the ball is controlled by pointing upwards or downwards and by rotating the wrist. When pointing upwards, the gravitational pull on the ball gets lighter and when pointing downwards it gets stronger. When rotating the wrist, the player can activate a horizontal boost on the ball, which needs to be charged by collecting chrystals, that spawn in hill valleys. The goal is to come as far as possible in one minute. The best strategies for that are to be found out by the player ;).

## Usage
The project can be found on its [Github](https://github.com/Bj3lla/IN4260MCT) page. From the main branch one should download the hillRunner folder (which contains the Godot project) and `sifi_receiver.py`. Furthermore the [SiFi Bridge CLI](https://docs.sifilabs.com/cli/) needs to be installed, to be able to run the python receiver script. Additionally all neccessary python libraries need to be installed. The missing ones can be seen in the error message when trying to run `sifi_receiver.py`. Since we did not compile the game, it can be launched from any system that has Godot installed (which is possible on Windows, Mac and Linux).

To run the game, first `sifi_receiver.py` needs to be run. While it is running, open the hillRunner project in Godot and press the run button in the top right corner. After starting the game, the SiFi BioPoint needs to be hold in horizontal position for a short moment for calibration. After that you are ready to go!