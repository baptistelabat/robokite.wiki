The goals of the control bar sensor are:  
-to be able to measure action of a kitesurfer  
-to be used as a feedback for the inner loop of the control loop

The kite bar sensor measures the steering angle and the trim tuning.
The first version of the sensor was using optical infrared sensor to count the slots on a rules.
The last version is using two potentiometers, one for the steering, and one for the trim, measuring the angle of a kind of compass.

![](http://3.bp.blogspot.com/-6cbQ70JfwIc/VZbFlcHF_fI/AAAAAAAAA2E/6dMfVwBAap0/s320/IMG_20150703_180659043.jpg)

Bill of materials  
-[433MHz radio link ](http://www.drotek.com/shop/en/home/372-receiver-transmitter-module-433mhz.html?search_query=433&results=14)
-17.3cm wire (to make an antenna)  
-[Arduino nano](http://www.drotek.com/shop/en/home/118-arduino-nano-v3.html?search_query=nano&results=4)  
-[connectors](http://connectique.e44.com/connecteurs/fiches/connecteur-avec-cable-ci-femelle-12-contacts-20cm-BTWF12.html) 
-9V battery  
-[9 V battery clip](http://alimentations.e44.com/piles/coupleurs-piles/lot-5-coupleurs-type-pression-en-forme-pile-9-volts-rectangulaire-SBCP9I-5.html)  
-3 [potentiometers 10K](http://composants.e44.com/potentiometres/potentiometres-rotatifs-lineaires/simples/0-25-w/potentiometre-lin-mono-10-kohms-axe-6mm-0.25w-plastique-PSE10K.html) 
A wood board of 5mm thickness  
1 screw, 1 nut, one ring  
-[cable tie](http://outillage.e44.com/quincaillerie/serre-cables/serre-cables/assortiment-colliers-rilsan-25-2.5-100mm-25-4.5-120mm-25-4.6-200mm-ASSCOL75.html) 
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




