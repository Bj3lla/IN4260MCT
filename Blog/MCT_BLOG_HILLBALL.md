# Hillball
As our project for the course of IN4260MCT we were tasked with creating a product in collaboration with SiFi labs using their products as an inspiration. We quickly came to an agreement that all of us wanted to try making a game, and after a round of crazy 8 we landed upon an endless runner which focuses on keeping momentum to get as far as possible. After a week we had our hands on the SiFi bands and got to figuring out how the player should interact with our game. We decided to use the Inertial Measurement Unit (IMU) as the controller for our game, and the photoplethysmogram (PPG) sensors to alter the soundtrack in a dynamic way.  

## Our controller - SiFi BioPoint

We decided on focusing on the SiFi Biopoint sensor as the intended unit to be used for our game. The SiFi Band has better gesture recognition and in many ways more robust then the biopoint, but anything made for the biopoint can be run using the band, while the opposite isn't always true. We also had access to two of each device so using the BioPoint made it easier for everyone to be able to test the game at any time. Even though the BioPoint might be slightly less robust than the SiFi Band there are still plenty of sensors to use! In addition to the two previously specified one can also get the following: ECG, EMG, EDA and skin temperature, so there was plenty of data to choose from.
![Picture of the biopoint](img/BioPointRender.png)
## Our engine - Godot

Having decided that we wanted to try making a game, we naturally had to find a platform for us to use to develop it. There are many to choose from, but we wanted something that had an actual physics engine, and being nerds we like anything open source. Since two of the team members had at least some experience with godot we ended up selecting it as our engine for the game.
![Godot Engine Logo](img/GodotLogo.png)
## The Data Flow

After having chosen our controller and a suitable engine for the project we had to figure out how to get from one to another. The SiFi biopoint is well documented and thanks to the python wrapper getting the readings from our desired sensors was simply a matter of a few lines of code in python, but figuring out a smart way to transmit the data to godot was something else. Using SiFi Bridge (the CLI alternative) one can easily output the data in many ways (CSV, LSL, TCP, or custom handlers), but we wanted to do some pre-processing in python using external libraries, so instead we ended up sending udp packets from python. In godot we create a socket and bind it to a predefined socket. All packets are then sent with a label defining what they carry, and based on this label they get unpacked and sent to the correct modules in godot. This solution worked nicely, and since we don't do much heavy processing in python it's relatively low latency.


## Screenshots example

![Screenshot of the game](img/HillBall_Gameplay.png)


## Vide Example (Gameplay)
> Unfortunately this has no sound as i had to make it a gif for the blogpost but believe us: there is music!

![A Gif of the gameplay](img/short%20gamplay%20hillball.gif)
