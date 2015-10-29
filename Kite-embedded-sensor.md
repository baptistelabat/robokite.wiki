The goal of the kite embedded sensor is to know kite attitude.
It could be used as well to make an estimation of kite position.

**Transmission of data:**
Radio link is chosen for easier use than a hard link. A standard telemetry kit for UAV is used.
The [following kit](http://www.drotek.com/shop/en/home/642-radio-telemetry-kit-433mhz-500mw.html?search_query=telemetry&results=19) can be used . The air part is plugged via serial protocol. The ground part can be plugged by USB. Note: the range of this kit should be 1km. But tests with flying sensor shown that messages were lost above 100m. And when tested in real conditions, some frames were lost only with kite line length (around 30m) when kite was on the ground. This might be related to interference with other 433MHz kit in use.

**Inertial Motion Unit:**
We want to measure roll, pitch and yaw of the kite. To get robust measurements you need a sensor with 3-axis accelerometer, 3-axis magnetometer, and 3-axis gyroscope.
The [following sensor](http://www.drotek.com/shop/en/home/62-imu-10dof-mpu6050-hmc5883-ms5611.html?search_query=IMU&results=31) can be used.
This board as well comes with a pressure sensor. However due to wind, apparent wind, and pressure in the waterproof pocket used, this sensor can not be used to deduce altitude.

**Processing Unit:**
An arduino nano is used. It receives the raw measurements of the sensors (via I2C), then make the fusion of the data to get roll, pitch and yaw (Madgick's algorithm). Mavlink protocol is used to encode the data (ATTITUDE message). Software can be found [here](https://github.com/baptistelabat/robokite/tree/master/Arduino/MPU9150_MS5611_IMU).

**Power:**
A 9V battery is used. This seems to enable around 1h30 of autonomy. A micro wind turbine could be used later to recharge it.


**Case:**
As the kite might fall in the water, a waterproof pocket is used. A smartphone one is used, as they are very common. For example http://www.paris-voile.com/pochette-etanche-smartphone-tablette/5464-pochette-etanche-telephone-portable-smartphone.html

**Support:**
A cardboard iss laser cut to place the components. The support iss sized in order to fit in the waterproof pocket. The source files are **[here.](https://github.com/baptistelabat/robokite/tree/master/Hardware/EmbeddedUnit)**

![](http://1.bp.blogspot.com/-N7vev-OOQDE/VZbFlproBRI/AAAAAAAAA2Q/H9lPD2TL86c/s320/IMG_20150703_143517045.jpg)


**Fixation:**
Some scratches are used to attach the waterproof pocket to the kite inflatable central beam. A piece is pinched to the pocket to avoid the scratch from sliding
![](http://2.bp.blogspot.com/-Q5rfENnfqEo/Vf8dsVS7J5I/AAAAAAAAA7Y/XsEtpGbweHY/s320/IMG_20150918_203719163.jpg)

**Complete list of material:**

![](http://1.bp.blogspot.com/-Bco3KagPTrU/VN0lHe5pnOI/AAAAAAAAAo4/-l8SDTSTkWY/s1600/IMG_20150211_171724243.jpg) 

-IMU 10dof + connector  
-Arduino nano  
-9V battery (rechargeable)  
-telemetry kit  
-waterproof pocket  
-scratch
