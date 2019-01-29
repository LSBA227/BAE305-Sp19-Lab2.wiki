# Lab 2 - Robot Build
# By: Lukas Banhidy
# Summary
The goal of this lab was to build a functioning robot from the components acquired from Sparkfun. The initial part of the lab was learning how to make correct solders, which would be used later on to to connect electronic components together.
# Materials
Materials used where the soldering iron and tin, the Sparkfun chassis plates, wheels, line follower boards, and battery pack as well as wires, two bread boards, and an Arduino.
# Assembly Procedures
# Step 1
The first step to build the robot is assembling the motors and wheels. First, the rear motor mounts have to be attached to each motor, followed by attaching the front motor mounts. After the each motor and motor mount assembly is finished, the motors then need to be attached to the bottom chassis plate on the outboard holes on the driver and passenger sides of the plate. Once snapped into place, the wheels can then be mounted onto the motors.
# Step 2
 Next comes the assembly of the line followers. Two line followers boards are placed on top of the line follower mount so that center clip protrudes through the center hole on the board. From here, three cables can be connected to each board; Red (VCC), White (OUT), and Black (GND). Now the line follower assembly can be mounted on to the bottom of the chassis in the center hole in the front and the wires can be fed through the large hole directly behind it.
# Step 3
 Installation of the battery pack comes next. First, insert the 4 batteries into the battery pack. Next, on the large hole to the rear of the bottom chassis plate and snap the retaining clip into place. 
# Step 4
 The chassis assembly can now be finished. Snap the nub caster into the rear center slot from the bottom side on the bottom chassis plate. Then, attach the side struts to each corner by snapping them into the bottom plate. Before affixing the top plate, route the cables to their respective sides through the round holes on the top plate, ensuring no wire will be pinched or is running to the incorrect side of the robot. Once that is completed, the top plate is the snapped into place on the side struts. The chassis is now complete.
![](https://www.flickr.com/photos/163706601@N07/39946487413/in/dateposted-public/lightbox/)
# Step 5
 Now comes the bread board work. First, insert and solder the header pins onto the power supply stick. Then, insert the pins into the half bread board and set aside. The TB-6612 H-Bridge now needs to be place on the mini bread board. With that completed, the half bread board, mini bread board, and the Arduino can now be placed onto the top chassis plate of the robot. 
![](https://www.flickr.com/photos/163706601@N07/33036047888/in/dateposted-public/lightbox/)
# Step 6
 With the bread boards and Arduino in place, the wiring now needs to be completed. Follow the chart below for wiring instructions.
![](view-source:https://www.flickr.com/photos/163706601@N07/39946534123/in/dateposted-public/)
# Step 7 
The robot is now completely assembled and needs to be inspected for functionality!
![](https://www.flickr.com/photos/163706601@N07/46186499184/in/dateposted-public/lightbox/)
# Test Procedure
The robot will be tested by connecting it to the Arduino program to see if the motors will drive the wheels. The line followers are then tested by covering one sensor at a time. When covered, the motor on the side of covered sensor should speed up and the opposite side should decrease in speed, as if the robot were turning in that respective direction.
# Test Results
If the motor drives the wheels but they are traveling in opposite directions, the motor that is going in reverse needs to have its black and red wires reversed in order for it to drive in the correct direction. Otherwise, if the robot does as prescribed in the test procedure, the robot has successfully been built and programmed.
# Discussion
The procedure to be the robot is rather straightforward and simplistic. The main concern during the build is connecting wires to the correct ports and ensuring no wires gets pinched in the assembly process. Be careful with the soldering as it can easily burn if touched and snap the parts into place with caution not too pinch your skin in between the components. 