This info was written for the USA Science and Engineering Fest, where we exhibited Motto's proficiency at cones. 

## What is MOTTO?
Motto is a miniature autonomous car. It’s based out of Fubar Labs, a hackerspace in New Brunswick, NJ. We have several Autonomous cars at Fubar Labs, including Otto, microOtto, BananaDrone, and Motto, which stands for “mini Otto”. 

Even though all of the cars at Fubar are different, they all share a common goal: to demonstrate that the technology of autonomous cars can be cheap and accessible to hobbyists. Also, eventually, to win races!

## What’s All the Stuff on Top of the Car?
Underneath, Motto, is still mostly a stock RC car. It’s the parts on top that allow it to drive itself. There are two main components in the system: the raspberry pi, and the fubarino. These are the two big circuit boards on the car. The raspberry pi is a tiny computer, which runs the software that looks at incoming camera images and determines the direction the car should go. The fubarino is an arduino-style microcontroller board, based on a PIC 32. We use the fubarino to communicate with the RC receiver and the motors on the car. 

There’s also a wide angle camera, and a panel with some lights and switches which are connected to the pi. The batteries on top of the car (18650s) are used to power just the Pi and the fubarino-- the original RC car battery is used to power all the car parts below. 

## How is it autonomous?
The car uses a convolutional neural network to figure out which direction to go. When the car is running in autonomous mode, the network receives images from the camera, and outputs a steering command for the car. This command is sent over serial to the fubarino board, which writes the command to the steering servo.

## What language are you using?
Most of the code for this project is written in python. We’re using the libraries Keras and Tensorflow for machine learning. In addition, all the code for the fubarino is written in arduino style C. 

## What is a Neural Network?
Despite its name, a neural network is nothing like a brain. A neural network is basically a complicated input/output function, with thousands (or millions) of internal parameters. These parameters change the way the function behaves for the inputs, and if you change the parameters in a particular way, you can make the function generate the outputs you want for specific inputs. This is called “training”. Then, if you input something which is similar to the inputs you trained with, the network will generate something similar to the outputs you trained with. 

In this case, the values we input to the network are the pixels in the image, and the output that we want is the correct value to send to the steering servo when the car sees that image. That way, when the car sees a similar image, the network will output the correct way to steer. 

## What kind of neural network do you use?
Our neural network is a convolutional network, which means that the internal structure of the network (the way the parameters are used) makes it easier to recognize visual patterns in the input. 

## How Does the Car Learn What to Do?
There are two steps that need to happen before Motto can drive autonomously: data collection and training. 
During data collection, we drive motto with a remote control. The fubarino reads the RC commands through the receiver and sends them to the raspberry pi, which is also recording images from the camera. This way, for every image we record, we also have the correct steering command for the car. 	

Data collection is a critically important part of the process. If you don’t collect good, consistent data that fully represents the behavior you want your system to have, your car will never drive the way you want it to. 

After we have collected data, we transfer the data over to the computer where we build the neural network from the data. This is the training process. During training, we use an algorithm which forces internal parameters of the network to change so that they respond to repeated patterns or stimuli in the input images. Once training is done, we take the completed network and put it back in Motto. 

## What information does the car use to drive?
Unlike a lot of autonomous vehicle solutions, Motto uses only an RGB camera. Each autonomous decision is made using only a single frame of RGB camera data, cropped down to 36x128 pixels. 

Although many other systems build a map of the area and use many complex (and expensive) sensors to localize the car in the area, Motto doesn’t save any map information, and makes its decisions based only on what’s in front of it at the time. Because of this, we can train Motto using data from one course, but drive it on a different course, as long as the course is defined in the same way (in our case, with cones).


	
