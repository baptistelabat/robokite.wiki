# This page presents installation of software.

This guide assumes your are familiar with command lines and how to launch python script.

# Hardware requirements

Check you have the appropriate hardware:
- Android mobile phone with version above 1.6 with webcam, accelerometers and magnetometers, wifi or (soon) Iphone mobile phone with iOS above 4.3
- Arduino card
- Wifi router (might be included in the mobile phone)
- Computer with connection to wifi network.

<wiki:comment>
You need to install ROS
Raspberry pi: the easiest way is to follow http://www.instructables.com/id/Raspberry-Pi-and-ROS-Robotic-Operating-System/step2/Writing-the-image-to-the-SD-card/ which provides a 1.2GB image of raspbian with ROS.
</wiki:comment>

## Mobile phone

- Android
- Install [Ip Webcam application](https://play.google.com/store/apps/details?id=com.pas.webcam).
This application is free but not open source. Feel free to donate and ask the developper to open it! http://ip-webcam.appspot.com/
- Install [ https://play.google.com/store/apps/details?id=jp.ac.ehime_u.cite.sasaki.SensorUdp SensorUDP application]

- Iphone
- Install ?? (please tell us) application

## Computer

- Install all the dependencies (You might need administrator rights)
- Install and configure [Arduino](http://arduino.cc/en/Main/Software) (tested with version 1.0.1)
- Install [python 2.7](http://www.python.org/download/releases/2.7.6/)
- Install [numpy and scipy](http://www.scipy.org/install.html). You can install with anaconda for example
- Install [simpleCV 1.3](http://www.simplecv.org/download)
- Install [pySerial 2.7](https://pypi.python.org/pypi/pyserial)
- Install [h5py 2.1.3](http://code.google.com/p/h5py/downloads/list) (optional). Select based on python version
- Install and configure [git](http://git-scm.com/downloads)
- Download the sources with
   git clone https://github.com/baptistelabat/robokite.git 
- Run setup.py (do not exist yet!)

- Open Arduino IDE.
- Open robokite/HBridgePWM/HBridgePWM.ino
- Compile and load to the arduino board (connected to your computer).
- Open the serial monitor (in Arduino Tools menu)
- Check that the motor is not connected, or if connected, that it is free to turn to avoid any problem
- Launch i10 in the serial monitor then 0.
- Check that the LED connected to pin 13 is switched off.
- Send 0.5 and check the LED is emitting light.
- Send 1 and check the LED is emitting more light

This corresponds to the inhouse PWM.

You are now ready for software test.

First launch setup.py test to check correct installation of python.

- Connect your computer and mobile phone to the same wifi network.
- Launch IP webcam.
- Choose the following configuration
- Resolution: 640x480 (it's enough)
- Qualité: 100 (the maximum)
- Orientation: depending on the way your mobile phone is fixed
- Port: 8080

- Launch the web server. The video should be displayed on the mobile screen, with an IP address
- Enter the internet address in a recent web browser. You should get to a page with some links enabling to see the video stream of your mobile phone in your computer web browser.
- Edit robokite/!ObjectTracking/DisplayIPVideoStream.py with the correct IP address. Save it and launch it. After a few seconds, you should see the video stream in a dedicated window (that you can now close)
- Select Actions... buttons in IP webcam, and choose "Exécuter en arrière plan". Answer OK when asked if you agree to run in background.

http://3.bp.blogspot.com/-pUe0I_pKfYA/UfQZeq_cfgI/AAAAAAAAAIU/yaNn_zo9GhU/s1600/Screenshot_2013-07-27-19-21-26.png

- Launch sensorUDP application on your mobile phone.
- Open a command window on your computer and check the IP address (ifconfig)
- Enter the IP address in sensorUDP.
- Choose the port 12345 (default one)
- Check the acceleration and magnetic check boxes.
- Choose fast mode
- Press enter to start sending messages.
- Please note that the application will run in background even if you exit. You will need to kill it from the application pannel.

http://2.bp.blogspot.com/-aQ6MFAkTZ5Y/UfQaEArVfkI/AAAAAAAAAIc/hJC-dPAfksQ/s1600/Screenshot_2013-07-27-19-29-17.png

- Launch robokite/!ObjectTracking/testUDP.py in a terminal on your computer.
You should now see some messages starting by A (acceleration) or M (magnetic) displayed in your terminal window (the acceleration rate is around ten times higher).

- Edit robokite/!ObjectTracking/simpleTrack.py with your mobile phone IP address (search the file for !JpegStreamCamera)
- Launch robokite/!ObjectTracking/simpleTrack.py