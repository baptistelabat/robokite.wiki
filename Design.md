# This page presents the differents designs

The following solution is retained:
- 2 control lines
- Fixed line length (retractation as option)
- Fixed power (as option)
- Ground (not suspended) actuators

# v0.5
This version is a major evolution. The prototype development spread from December 2013 to July 2014.
It aims at controlling a kitesurfing wing with two motor (one for steering, of for depower).
The addition of depower control was found necessary during field tests. Due to turbulence, the control of the kite was sometimes lost, as it was not possible to change the angle of attack on previous version.  
A sensor was specifically designed to measure the depower, and a pulley system to be able to control independently steering and power.

![v0.5](http://2.bp.blogspot.com/-qCvawzyvuhw/U59wOKt_umI/AAAAAAAAAh8/uRY4uU6uFw8/s1600/DSC03464.JPG)

# v0.4

The motor position was changed to have a more compact solution (according to Mawuko advice). As a result the tension line are no more balanced, and some ball bearings where added to transfer effort to stocks. The main stick which was holding the camera was suppressed. 

![Winch](http://4.bp.blogspot.com/-uQYB7xwyemk/UiDGfpr1_PI/AAAAAAAAAOk/LCBVCjdHivg/s1600/DSC02901_modified.JPG)
A wichard release was added to enable to safely release the kite. The control lines are going to the kite control bare, then going back to the wichard release. The central line chicken loop is attached to a strap which is directrly going to the wichard release.
![Kite control bar](http://3.bp.blogspot.com/-2wSGuoFfug0/UiDGjLJx0yI/AAAAAAAAAO4/dmVUvqhQMvE/s1600/DSC02902_modified.JPG)
Pulling the purple line enable to release the 3 lines and the whole kite
![Safety release](http://2.bp.blogspot.com/-BJyqyAPMcTA/UiDNJdtpFdI/AAAAAAAAAP4/LCpjACZDoOo/s1600/DSC02897_modified.JPG)
The strap is used to manually tune the power
![Strap](http://2.bp.blogspot.com/-Yr-EuFFrkXE/UiDNFvnmbTI/AAAAAAAAAPo/2aRr4q-efyA/s1600/DSC02896_modified.JPG)
The little wood rod is used to restrict the motion. When it reaches the line guide it is blocked and the torque limiter of the screwdriver is activated.
![Stock](http://3.bp.blogspot.com/-Y57zaEusPJQ/UiDGiZzJPtI/AAAAAAAAAOw/y8Bg9iyIbmg/s1600/DSC02903_modified.JPG)
A strap is used to attach the control lines to the kite bar. The width enables not to destroy the grip. The attachment point is chosen in order to turn a bit the control bar around its axis.
![Strap](http://2.bp.blogspot.com/-9rcQyn-SeWI/UiDGmyZtPaI/AAAAAAAAAPI/th1OzMD0Yeg/s1600/DSC02906_modified.JPG)
A potentiometer was fixed to the control bar to enable measuring the bar position and make closed loop control on it. Only a strap, a potentiometer and some colsons were used.
![Potentiometer](http://2.bp.blogspot.com/-YcESNMMeWE4/UiDEGyEvd6I/AAAAAAAAAOU/qvlqYvHGPI0/s1600/DSC02887_modified.JPG)
# v0.3

 A stick was added to keep the main stick up and to attach the camera. A rail was added to allow the main stick to move.
![v0.3](http://1.bp.blogspot.com/-TKiyZt7xKho/UfMGS3WrMRI/AAAAAAAAAHk/NO6BKZh3N4s/s1600/DSC02667_modified.JPG)

 
# v0.2

 The lines were directly attached to a drill of 10mm diameter (maximum diameter) only recovered by a piece of tape.
 The pulleys position was modified so that the lines do not roll on the same part of the drill. This was much more robust.
 The screw driver was directly tied to the wood board (not the axis). This was reducing the damping, but was not good as transversal forces were applied on the drill. 
![v0.2](http://2.bp.blogspot.com/-3G-uH6_XNMA/UfQvHMqC8RI/AAAAAAAAAIs/3gwySsKeC3A/s1600/DSC02635_modified_1.JPG)

# v0.1

 A complete software was developed to be able to get kite position and orientation from mobile phone webcam, accelerometer and magnetometer.
![v0.1](http://3.bp.blogspot.com/-2lJ-KDrgKT8/UcIMUzpf0NI/AAAAAAAAAEo/TPW6K-iadj4/s1600/Screenshot+from+2013-06-19+02:54:13.png)
 
 On the mechanics part, two pulleys were added to guide the line. The pulleys were fixed to a wood board in which a hole was drilled to host the screwdriver axis.
 The two lines were firmly attached to the axes. A few loops were made before
 
 The mechanical part was tested thanks to some loads made with bottles of water.
 The damping was too important on the screw driver axis. The plastic spool broke under the force in action. The lines were then rolling on each other.
![system](http://1.bp.blogspot.com/-2emFAQCqPJE/UfQvmE_bD6I/AAAAAAAAAI0/3m9kSvMYMTc/s1600/DSC02634_modified_1.JPG)
![system drawing](http://4.bp.blogspot.com/-l16TGUbh-ic/UfQ0cLIBiBI/AAAAAAAAAJE/JLK4cIvGe3U/s1600/DSC02799_modified.JPG)

# V0.auto

The same system was used. However it was tested by replacing the kite by a green freesbee which was hung to a line rolled over the spool. The freesbee was going up and down as the motor was turned in a direction or other.
A mobile phone was filming the freesbee with Ip Webcam software. The image was sent by wifi to a computer. The python library simpleCV was used to detect the position of the freesbee in the image. A simple PID was done on the position. The resulting command was sent by serial connection (in a USB cable) to the arduino board which was controlling the motor.

This was a proof of the concept of closed loop control using visual measurement. However, the position was noisy and gains were low due to latency in the video processing. The system was as well not secure enough when the freesbee was going out of the screen.

[![Youtube video](http://img.youtube.com/vi/2G9fwf_gpMQ/0.jpg)](http://www.youtube.com/watch?v=2G9fwf_gpMQ)

# V0.manual

The very first version was composed of a hacked electric cordless drill (or electric screw driver) with a spool fixed around a cork stopper of a wine bottle in which was inserted the screw driver ending.
The two kite lines were joined together with a line of a few meters.
This line was rolled around the spool.
The motor was controlled through a L6205 HBridge which was controlled by an arduino. Interface was a simple potentiometer.
![H Bridge](http://4.bp.blogspot.com/-4kc0N3GpKh4/UVNshneqbFI/AAAAAAAAACc/Q1CWd57NoNU/s1600/DSC01802.JPG)
An inhouse Pulse Width Modulation with a minimal ON time was developped, as the motor was not started correctly when using the arduino PWM pins (through firmata for example).
The electronics was put in a cartoon box.

The screwdriver was fixed with a strap to the 12V car battery which was used to power the motor.
A 9V battery was used to power the Arduino.

This was not efficient because the line was sliding on the spool. Using more loops around the spool would have created knots.
Another problem was that the line was not guided and was not staying in the spool.
The cartoon box was enough to protect the electronic from a few drops of rain.
The inhouse PWM algorithm was introducing delay when command was changing.
There was no feedback of the speed or position.

![System on bike](http://3.bp.blogspot.com/-r37kWVRFDZw/UVNs71Gyu4I/AAAAAAAAACg/t1s4a6SCrDk/s1600/DSC01799.JPG)







 