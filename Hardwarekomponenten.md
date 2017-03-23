[< Home](home)

------

## __Motoren und Propeller__:

![motor.jpg](img/hardwarekomponenten/motor.jpg)

Vorab eine Warnung: die Propeller blades schneiden quasi durch die Luft und heißen nicht umsonst so. Deshalb sollte man immer sehr vorsichtig sein, da ein Propeller auch einem Menschen ernsthafte Verletzungen zufügen kann. Somit lieber immer genug Abstand zum Quadrocopter und eine Möglichkeit zum wegrennen haben.

Es gibt viele verschieden Variationen von Propellern. Hier ist es schwer zu sagen welches die richtigen sind aber man sollte beachten, dass Propeller und Motoren immer zusammenarbeiten müssen. Für ein Set von Propellern muss also ein Set von Motoren verwendet werden, welche die Propeller sowohl beschleunigen als auch bremsen können. Je leichter der Propeller, desto mehr Motoren können verwendet werden.

Es macht also Sinn ein bereits oft getestetes Set aus Propellern und Motoren zu kaufen. Dabei ist das DJI F450 eine günstige und auch gut bewertete Kombinationen von Benutzern, die bereits mehrere diverse Propeller und Motoren getestet haben.

### Brushless-Motoren
Die Motoren für Quadrocopter bezeichnet man als "brushless": Beim Brushless-Motor wird die Drehung des Rotors durch zwei Magnetfelder erreicht und ein Regler ersetzt die Kohlebürsten eines Bürsten-Elektromotors der so die Magnetfelder steuert. Der Regler (hier ESC E300) hier ist unbedingt notwendig, da der Brushless-Motor nicht direkt an Gleichspannung betrieben werden kann, sondern er benötigt eine Steuerelektronik, die ein dreiphasen-Wechselfeld erzeugt. 

![brushless_animation.gif](img/hardwarekomponenten/brushless_animation.gif)

Brushless-Motoren sind also Drehstrom-Synchronmotoren bei denen die Wicklungen in drei Magnetfelder nacheinander in Gleichspannung gelegt werden. Zur Versorgung des Motors sind drei Außenleiter notwendig über die rotierend Phasen (Strom) geschalten werden. Werden zwei von drei um 120 Grad versetzte Wicklungen unter Strom gesetzt, entsteht ein Magnetfeld, das den Rotor mit Permanentmagneten mitnimmt und in Drehung versetzt. Da die Wicklungen sinusförmig und zeitlich gesteuert um 120 Grad versetzt, unter Strom gesetzt werden, entsteht das „rotierende“ magnetische Drehfeld und der Rotor dreht sich weiter.

Das User-Manual von den Motoren und ESC-Reglern findet man übrigens im GitHub Repository.

## __ESC Regler__:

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

## __Rahmen/Gerüst__:

## __Raspberry Pi B+__:

## __Sensoren__:



* Raspberry Pi B+:

Der Raspberry Pi ist ein Einplatinencomputer von der britischen Rasperry Pi Foundation. Beim Modell B+ stehen 40 GPIO Pins zur Verfügung. Für was ein einzelner Pin steht ist im diesem [Diagramm](https://www.google.de/search?q=J8+Header&rlz=1C1CHBF_deDE712DE712&espv=2&source=lnms&tbm=isch&sa=X&ved=0ahUKEwja2eTjguXSAhUFMJoKHS8dDJEQ_AUIBigB&biw=1536&bih=735#imgrc=1ckeso2zrbzqdM:) zu sehen. Mit dem Raspberry Pi arbeitet man am einfachsten mit einem Linuxsystem wie Ubuntu auf dem Arbeitsrechner, da man hier ein gutes Terminal um sich z.B. per SSH auf den Raspberry Pi zu verbinden. Beim Raspberry Pi an sich bietet sich das Betriebssystem Raspian an (hier das Raspian Jessie Lite). 

* DJI F450 Flame Wheel ARF:

Dieses Kit beinhaltet eine Hauptplatine auf welche die Stromversorgung der Motoren gelötet wird. An diese Platine werden die 4 mitgelieferten Arme montiert. Außerdem beinhaltet das Kit 4 ESC E300 Regler, für die 4 E300 Tuning Motoren (E305 wäre der Nachfolger). Außerdem sind noch passende Schrauben im Set dabei und in meinem Fall war noch ein Landegestell mitinbegriffen. Dieses kann aber auch günstig nacherworben werden.

