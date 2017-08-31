[< Home](home)

------

In this description of the Hardware i used the [Construction Guide](https://github.com/PiStuffing/Quadcopter/blob/master/PhoebeQC.pdf) of Andy Baker, which helps me to explain some components.

## __Motors und Propellers__:

![motor.jpg](img/hardwarekomponenten/motor.jpg)

First the mandatory warning: propellers blades are called so as they cut through the
air. They are also very capable of cutting through you. Always be careful and always
be ready to run.

There's a huge variety of propellers; I can't really give advice as to what's best for
your setup. The one piece of advice I have learned is that for a given set of props, you
need to use a set of motors capable of running them both to speed them up and slow
them down.

The lighter the propeller, the easier it is for a broader set of motors to be used.

However having spend an awful lot of money trying out motor / propeller
combinations, my advice would be to buy matched pairs - probably the best I've used
have been the combination of props and motors made by DJI for their F450 platform,
and at the other end of the cost spectrum, the props and motors made by T-motor.

### Brushless-Motors
The motors used for quadcopters are brushless; that means the magnets are attached to
the spindle, and coils are attached to the body; as current is passed though a could, the
magnets are attracted to it, and the motors rotates until the motor and could is aligned.

The motors for a quadcopter are called "brushless": that means the rotation of the rotor is achieved by two magnetic fields, and a regulator replaces the carbon brushes of a brush electric motor which thus controls the magnetic fields. The controller (here ESC E300) is absolutely necessary, since the brushless motor can not be operated directly to DC voltage. Instead, it requires a control electronics that generates a three-phase alternating field.

![brushless_animation.gif](img/hardwarekomponenten/brushless_animation.gif)

Brushless motors are therefore three-phase synchronous motors in which the windings in three magnetic fields are successively placed in direct voltage. To supply the motor, three external conductors must be connected via the rotating phases (current). If two out of three windings offset by 120 degrees are energized, a magnetic field is created, which carries the rotor with permanent magnets and sets it in rotation. Since the windings are sinusoidal and offset by 120 degrees, the "rotating" magnetic rotating field is generated and the rotor continues to rotate.

The user manual of the motors and ESC controllers can be found in the GitHub repository.

## __ESC regulators__:

![esc.jpg](img/hardwarekomponenten/esc.jpg)

ESC stands for "electronic speed controller". The ESC takes a single signal from his flight controller and converts that to high power pulses to the motor. The signal from the flight controller is called PWM. Nice to know: in the ESC is a microcontroller.

If you're interested in what the microcontroller does in detail, I recommend googling "Simon Kirby ESC firmware" which is open source.

## __Batteries and Charger__:

Quadcopters are generally powered by LiPo (lithium polymer) batteries. These have a huge power to weight ratio - for the amount of power they can deliver, they weigh very little. But this huge power to weight ratio makes them very similar to a bomb, and if mistreated, they will burst inot flames or explode. Treat the Lipo with respect: especially do not overload it and use always a special Lipo Charger with a balance function. The Lipo can also be destroyed when it is stored for a long time.

### How to detect a overload LiPo
* voltage dips under load ( < 3.3V per cell)
* batterie after discharging very hot. > 60°C hurts badly!
* total utilization of the capacity. > 80% Utilization of the nominal capacity is not meaningful.
* Leerlauf-Zellspannung sollte nie unter 3.6V liegen oder fallen.

Consider these 4 points and you will have a high cycle number and more fun with the Lipo.

Because a quadcopter requires a lot of power but has to be as light as possible, there are only used Lipo-Batteries for a quadcopter. A normal lipo cell can produce a power of 3.7V. At quadcopters, there are mostly batteries used with more than one cell. The cells are connected in series to produce more power. To place your batterie right, i will describe my Lipo in the following text.

### Turnigy 3S LiPo-Pack 11,1V 2200mAh 20-30C 2C:

* 3S LiPo-Pack: specific voltage, 3S - 3 x 3.7V LiPo cells connected in series = 11.1V Batterie.
* 11,1V: should be clear after point 1
* 2200 mAh (milli Ampere hours): has a capacity of 2200 mAh, the batterie can produce a power of the specific voltage at 2200 mA for one hour.
* 20-30C: Burst Power of the Batterie, here 20-30 times the capacity of 2200mAh - the batterie can spend with power burst 44-66A.  
* 2C: not always in the description, Stands for how fast the battery can be charged. At 1C thus 2200mA and at 2C - 4400mAh

With all this knowledge should be clear to treat the Lipo-Batterie careful and to use it in the right way. Charge and discharge them careful, also don't discharge under a certain limit, because you can't charge then it again. Only charge with a special LiPo-Charger, which has the ability to regulate the loadingspeed on the basis of what is determined by the batterie. If your batterie has more than one cell it's important to charge with the balance function, which distribute the voltrage in each cell uniformly. Also the charger should have the ability to stop charging after the Lipo is full. So just spend a bit more mony for a good charger. (my charger: iMAX B6AC RC Lipo NiMH 3S RC Akku Batterie Digitale Balance Charger)

## __Framework__:

Most DIY quadcopters have a selfmade framework, but this was not the important aspect at my project so i bought a almost ready to fly set (DJI F450). The Framework should be great enougth to place an Arduino Uno, the batterie and some sensores and modules on it. You should also fix them on the quadcopter to save them from a crash. 

## __Arduino Uno__:

The Arduino Uno is a microcontroller board based on the ATmega328P. It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started. With the integrated development environment, which is supplied by Arduino, it's easy to upload the code onto the board. You can tinker with your UNO without worring too much about doing something wrong, worst case scenario you can replace the chip for a few dollars and start over again.

## __Sensors and Modules__:

### __MPU6050__:

![mpu6050.jpg](img/hardwarekomponenten/mpu6050.jpg)

The most important sensor is the MPU6050 IMU (Intertial Measurement Unit), which has 3 Gyroscopes with the angles (pitch, roll, yaw) of the axis and 3 accelerometers (left-right, back-forward, up-down). You need the MPU6050 to correct continiously the stabilization of the drone. If the center of gravity is not perfect in the middle of the quadcopter, it will not take of perfect vertical and will crash. Also if there is a gust of wind, the quadcopter has to reacte on it and should it compensate, that the axis are again in the hover position. This 6 sensors are following the principal of the right-hand rule (thumb - X, index finger - Y, middle finger - Z). With the right-hand rule it's easy to check, which is the positive direction of each axis. The following diagramm will show you that:

![mpu6050axes.png](img/hardwarekomponenten/mpu6050axes.png)

### __XBee Series 1 Pro__:



### __Voltage converter__:

Nun brauchen aber nicht nur die Motoren eine Stromquelle sondern auch der Raspberry Pi. Dieser benötigt aber 5V als Eingangsspannung, die 11,1V aus dem LiPo-Akku würden ihn zerstören. Um also die richtige Spannung für den Raspberry Pi zu erhalten kann man einen DC-DC Wandler zwischen den Akku hängen der aus der 11,1V Spannung eine 5V Spannung erzeugt. Statt eines Spannungswandlers gibt es auch die Möglichkeit einen UBEC (Universal Battery Electronic Controller) zu verwenden, der die Voltzahl auf das reduziert was das Kontrollschaltsystem benötigt. Eine weitere Möglichkeit wäre eine zweite Batterie, zum Beispiel eine kleine Powerbank, die bereits die richtige Spannung liefert. Dadurch sinkt die Kapazität des LiPo-Akkus nicht so schnell aber der Quadrocopter muss mehr Gewicht tragen. 





