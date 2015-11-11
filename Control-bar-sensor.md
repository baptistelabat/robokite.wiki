The goals of the control bar sensor are:  
-to be able to measure action of a kitesurfer  
-to be used as a feedback for the inner loop of the control loop

The kite bar sensor measures the steering angle and the trim tuning.
The first version of the sensor was using optical infrared sensor to count the slots on a rules.
The last version is using two potentiometers, one for the steering, and one for the trim, measuring the angle of a kind of compass.

![](http://3.bp.blogspot.com/-6cbQ70JfwIc/VZbFlcHF_fI/AAAAAAAAA2E/6dMfVwBAap0/s320/IMG_20150703_180659043.jpg)

Bill of materials  
-433MHz radio link  
-17.3cm wire (to make an antenna)  
-Arduino nano  
-connector  
-9V battery  
-9v battery clip  
-3 potentiometers 10K  
A wood board of 5mm thickness  
1 screw, 1 nut, one ring  
-colsons  
-line support  
-arm 1  
-arm 2  
-ring  

-support 1  
-support 2  
-support 3  

-2xplastic 1  
-1*plastic 2  


Tools:  
-soldering iron  
-thermo gain  
-usb cable  

Connection:  
A radio link 433MHz was used

Power:  
A 9V battery is used

Processing:  
An arduino nano board is used to read the potentiometers values and send them via RF link.
The arduino sketch is [here](https://github.com/baptistelabat/robokite/tree/master/Arduino/KiteBarUnit2)

Support:  
Some pieces are made of wood, and laser cut. Some are 3D printed. The files can be found [here](https://github.com/baptistelabat/robokite/tree/master/Hardware/KiteBarUnit)

Print the 3D pieces




