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

ESC steht für "electronic speed controller". Der ESC Regler erwartet ein Signal von seinem Flug-Controller welches in Form eines PWM-Signals sein muss. Dieses Konvertiert der Regler zu hohen Leistungsimpulsen und leitet diese an den Motor weiter. Gut zu wissen: im ESC befindet sich ein Microcontroller.

Wer sich für den Microcontroller hier im Detail interessiert findet in Google unter "Simon Kirby ESC firmware" bestimmt die richtigen Informationen und kann sich in die Open Source Software einlesen. 

## __Akkus und Ladegerät__:

Für RC Modellbau wird generell ein LiPo (lithium polymer) Akku verwendet. Diese haben eine hohe Leistung im Vergleich zum Gewicht. Aber diese große Power mit geringen Gewicht kann sehr schnell zu einer kleinen "Bombe" werden, bei der falschen Behandlung kann der Akku in Flammen aufgehen oder sogar explodieren. Man sollte ihn also immer mit etwas Respekt behandeln: vor allem sollte der Lipo nicht überlastet werden und man sollte immer einen speziellen LiPo Balance Charger verwenden. Auch kann ein Lipo Akku bei der falschen Lagerung über einen längeren Zeitraum zerstört werden.

### Woran erkennt man einen überlasteten LiPo-Akku?
* Spannungseinbrüche unter Last ( < 3.3V pro Zelle)
* Akku nach Entladung extrem heiß. Wärmer 60°C schadet stark!
* Volle Ausnutzung der Kapazität. Über 80% Nutzung der Nennkapazität ist nicht sinnvoll.
* Leerlauf-Zellspannung sollte nie unter 3.6V liegen oder fallen.

Werden diese 4 Punkte berücksichtigt kann man eine hohe Zyklenanzahl von dem Lipo-Akku erwarten und somit mehr Spaß und Freude daran. 

Da ein Quadrocopter viel an Leistung benötigt aber gleichzeitig auch so leicht wie möglich sein muss, werden nur LiPo-Akkus für einen Quadrcopter verwendet. Eine normale LiPo Zelle kann eine Leistung von 3.7V erbringen, bei Quadrocoptern werden gerne Akkus eingesetzt, bei denen mehrere von diesen Zellen in Reihe geschaltet werden um eine höhere Leistung zu bringen. Um seine Batterie richtig einordnen zu können beschreibe ich im Folgenden meinen gekauften Akku.

### Turnigy 3S LiPo-Pack 11,1V 2200mAh 20-30C 2C:

* 3S LiPo-Pack: spezifierte Voltzahl, 3S - 3 x 3.7V LiPo Zellen in Reihenschaltung wird zu einer 11.1V Batterie.
* 11,1V: müsste nach der vorherigen Erklärung klar sein
* 2200 mAh (milli Ampere Stunden): hat eine Kapazität von 2200 mAh, der Akku kann also eine Leistung mit der spezifierten Voltzahl bei 2200mA für eine Stunde erbringen.
* 20-30C: Burst Power einer Batterie, hier 20-30 mal die Kapazität von 2200mAh - der Akku kann also mit Power Burst 44-66A erbringen.  
* 2C: steht nur manchmal dabei, steht für wie schnell der Akku aufgeladen werden kann. Bei 1C also 2200mA und bei 2C - 4400mAh. 

Mit all diesem Wissen ist nun klar dass ein LiPo-Akku vorsichtig behandelt werden muss und auch nicht falsch benutzt werden darf. Sie müssen vorsichtig geladen und entladen werden, außerdem sollte nicht unter ein gewisses Limit entladen werden, da es dann gefährlich wird wieder zu laden. Deshalb haben die Akkus ein gewisses Sicherheitsschaltsystem um gegen Kurzschlüsse zu schützen. Auch muss der Akku mit einem speziellen LiPo-Ladegerät geladen werden, welches die Möglichkeit hat die Ladegeschwindigkeit zu regulieren anhand von dem was es bei der Batterie ermittelt. Sobal der LiPo-Akku mehr als eine Zelle hat ist wichtig dass das Ladegerät eine Balancefunktion besitzt, welche die Spannung in den einzelnen LiPo Zellen gleichmäßig verteilt. Außerdem sollte das Ladegerät nach dem Vollladen automatisch abschalten. Somit also für ein geeignetes Ladegerät lieber mal 10€ mehr ausgeben und nicht zu arg sparen.

### Raspberry Pi Stromquelle

Nun brauchen aber nicht nur die Motoren eine Stromquelle sondern auch der Raspberry Pi. Dieser benötigt aber 5V als Eingangsspannung, die 11,1V aus dem LiPo-Akku würden ihn zerstören. Um also die richtige Spannung für den Raspberry Pi zu erhalten kann man einen DC-DC Wandler zwischen den Akku hängen der aus der 11,1V Spannung eine 5V Spannung erzeugt. Statt eines Spannungswandlers gibt es auch die Möglichkeit einen UBEC (Universal Battery Electronic Controller) zu verwenden, der die Voltzahl auf das reduziert was das Kontrollschaltsystem benötigt. Eine weitere Möglichkeit wäre eine zweite Batterie, zum Beispiel eine kleine Powerbank, die bereits die richtige Spannung liefert. Dadurch sinkt die Kapazität des LiPo-Akkus nicht so schnell aber der Quadrocopter muss mehr Gewicht tragen. 

## __Rahmen/Gerüst__:

Bei vielen DIY Quadrocoptern ist der Rahmen selbstgemacht. Da dies kein wichtiger Aspekt bei mir war habe ich mir ein fertiges Set gekauft, das bereits alles beinhaltet. Wer aber auch hier alles selbst erstellen möchte, sollte sich online mal erkundigen auf was man so achten muss.

Das Gerüst sollte allerdings groß genug sein, damit der Raspberry Pi, die Akkus und benötigte Sensoren darauf Platz finden. Diese Komponenten müssen außerdem fest befestigt werden und vor einem Crash geschützt werden. Eine Befestigungsmöglichkeit wären Velcro Stripes, doppelseitige Klebebänder, Kabelbinder usw.

## __Sensoren und Module__:

### __PCA9685 16 Channel 12 Bit PWM Servo Driver__:

![pca9685.jpg](img/hardwarekomponenten/pca9685.jpg)

Das PCA9685 Modul wird benötigt um ein sauberes PWM Signal zu erzeugen. Da der Raspberry Pi nur einen Hardware-PWM besitzt (GPIO18) und selbst bei diesem sogenannte [Jitter](https://de.wikipedia.org/wiki/Jitter) entstehen kann mit dem Raspberry Pi ohne weiteres kein Quadrocopter gut betrieben werden. Das PCA9685 (original von Adafruit) ist ein Breakout-Board mit 16 PWM-Anschlüssen. Die Servomotor-Steuerung ist I2C-gesteuert und verfügt über einen eingebauten Taktgeber, wodurch sie freilaufend ist. Lediglich 2 Pins bieten die Kontrolle der 16 PWM-Ausgänge. Die PWM-Frequenz ist bis ca. 16 KHz einstellbar.   

### __MPU6050__:

![mpu6050.jpg](img/hardwarekomponenten/mpu6050.jpg)

Der MPU6050 ist eine IMU (Inertial Measurement Unit), der durch 3 Gyroscopes die Drehwinkel (pitch, roll, yaw) der Achsen und die Beschleunigung (Left-Right, Back-Forward, Up-Down) mit 3 Beschleunigungsmessern misst. Diese 6 Sensoren folgen dem Prinzip der Rechten-Hand-Regel (Daumen - X, Zeigefinger - Y, Mittelfinger - Z). Mit der Rechten-Hand-Regel ist es einfach herauszufinden, welches die positiven Richtungen der Achsen sind. Das folgende Diagramm verdeutlicht dies nocheinmal: 

![mpu6050axes.png](img/hardwarekomponenten/mpu6050axes.png)

## __Raspberry Pi B+__:

Der Raspberry Pi ist ein Einplatinencomputer von der britischen Rasperry Pi Foundation. Beim Modell B+ stehen 40 GPIO Pins zur Verfügung. Für was ein einzelner Pin steht ist im diesem [Diagramm](https://www.google.de/search?q=J8+Header&rlz=1C1CHBF_deDE712DE712&espv=2&source=lnms&tbm=isch&sa=X&ved=0ahUKEwja2eTjguXSAhUFMJoKHS8dDJEQ_AUIBigB&biw=1536&bih=735#imgrc=1ckeso2zrbzqdM:) zu sehen. Mit dem Raspberry Pi arbeitet man am einfachsten mit einem Linuxsystem wie Ubuntu auf dem Arbeitsrechner, da man hier ein gutes Terminal um sich z.B. per SSH auf den Raspberry Pi zu verbinden. Beim Raspberry Pi an sich bietet sich das Betriebssystem Raspian an (hier das Raspian Jessie Lite). 

