# Authors

* Youssef Nassef - 900171507
* Youssef Hussein - 900170368

[Github Repo](https://github.com/YusufSherif/ES-Irrigation-System)

# Motivation


Indoor plant businesses has been a market who have been growing steadily in the past years. People who grow plants in their homes with the intention to sell them later can make up to 15,000$ a year on a part time basis and up to 55,000$ a year on a full time basis. Which raises the question, how can create a system that can compensate for the difference between what a part-time and a full-time person can do? In that way, a person can gain up to 40,000$ using technology only. Which is why our project consists of an irrigation system that does not need human input at all. 


***


# Project Description

This project will be designed for the STM32L4KC Nucleoboard, using embedded C. The project’s goal is to create an autonomous comprehensive small-scale greenhouse system monitoring the temperature, humidity, and light levels of the surrounding environment of the plant, as well as the moisture levels in the plant basin soil. 

Using these readings and based on set thresholds and conditions, the microcontroller will be able to turn on or off the output devices of the system. The initial proposed conditions are as follows:

Artificial lights should be turned on during the day if no sufficient light is read by the sensor. Otherwise during nighttime, they should be turned off.
A DC fan should be turned on if the environment temperature passes a certain threshold. Upon reaching a proper temperature, the fan should be turned off.
A dehumidifier system, which consists of either a fan which takes air from inside the environment to the outside acting as an exhaust fan to remove humidity, or a tube with water continuously passing through it. The dehumidifier system should be turned on when the environment passes a certain humidity level and turned off when it reaches the set threshold.
The irrigation system should be turned on when the soil moisture levels are below a certain threshold and turned off again when they pass the threshold indicating a good enough moisture level. This is to ensure that the plant is constantly hydrated at the correct levels.


***

# Project Design

![High-Level Design](https://drive.google.com/uc?export=download&id=1qwtARkTIHxk8qVp5xV7sIUSXNi1iruiZ)



***

# Needed Components
## Software components
1. Keil uVision5
2. STM32CubeMX

## Hardware components
1. STM32l432kc Nucleoboard
2. DS3231 Temperature Sensor 
3. 2 x 5V DC Fan Size 5×5 cm2
4. Grow Light
5. 12V Electric Solenoid Valve 180 Magnetic N/C Water Air Inlet Flow Switch ½
6. Voltage regulator

***

# Step 1
For our prototype, we decided to test our application initially on 1 plant only. We built a glass box to be our greenhouse. We placed a pot of mint inside it since we found that mint would be easier to grow quickly for the purposes of that demo. We tried to setup the four sensors and the four corresponding components that are able to take action based on the sensors outputs.

![Demo](https://drive.google.com/file/d/1c6dpbKFHuLaEZ2GiRBYzoMT_V65IvaU3/view?usp=sharing)  

***

# Step 1 Challenges
During the implementation of this prototype, we encountered some challenges such as:
1. We could not find a grow light compatible with the microcontroller voltage, so we simulated the light with a normal LED.
2. The water valve that controls the flow of the water works with 12V, which was very challenging to get it to work with our microcontroller. 
3. Setting up an electrical system that close to a water source was a big challenge for which we needed to accomodate.

***

# Work to be done for step 2
1. We need to create a mobile application for the user to be able to control their desired thresholds.
2. We need to change the LED lights with actual grow lights.
3. We need to get the humidity sensor to work.
4. We also plan to test our application on different plants simultaneously to better simulate an actual greenhouse.


***

# Final step

For the final step, we have implemented a functional house plant care system that can easily monitor a plant's soil moisture, surrounding temperature, and light and take considerable action accordingly. In addition, to add more generality to our system, we have created a simple user interface so that users can check and change any thresholds they deem are important for the survival of a certain plant.

## Application features
1. Easy to use: All the user has to do is to put the boards into a greenhouse, put the soil moisture sensor in the plant's soil and configure their preferred thresholds using the app.
2. The plant supports up to 6 different plants in the same greenhouse, all that has to change is the plugging of soil moisture sensors in the other plants.
3. Our User Interface is very friendly and simple, it consists of a simple application that has buttons to increase/decrase different thresholds.
4. Power consumption: our application runs on a MHz clock, which significantly decrases the power.
5. Cost friendly: The whole system cost us less than 500 EGP, with the lightbulb and the Selenoid Valve/Water Pump accounting for 50% of that cost. 