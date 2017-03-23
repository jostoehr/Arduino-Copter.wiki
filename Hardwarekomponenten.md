[< Home](home)

------

## __Motoren und Propeller__:

![motor.jpg](img/hardwarekomponenten/motor.jpg)

Vorab eine Warnung: die Propeller blades schneiden quasi durch die Luft und heißen nicht umsonst so. Deshalb sollte man immer sehr vorsichtig sein, da ein Propeller auch einem Menschen ernsthafte Verletzungen zufügen kann. Somit lieber immer genug Abstand zum Quadrocopter und eine Möglichkeit zum wegrennen haben.

Es gibt viele verschieden Variationen von Propellern. Hier ist es schwer zu sagen welches die richtigen sind aber man sollte beachten, dass Propeller und Motoren immer zusammenarbeiten müssen. Für ein Set von Propellern muss also ein Set von Motoren verwendet werden, welche die Propeller sowohl beschleunigen als auch bremsen können. Je leichter der Propeller, desto mehr Motoren können verwendet werden.

Es macht also Sinn ein bereits oft getestetes Set aus Propellern und Motoren zu kaufen. Dabei ist das DJI F450 eine günstige und auch gut bewertete Kombinationen von Benutzern, die bereits mehrere diverse Propeller und Motoren getestet haben.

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

Woran erkennt man einen überlasteten LiPo-Akku?
* Spannungseinbrüche unter Last ( < 3.3V pro Zelle)
* Akku nach Entladung extrem heiß. Wärmer 60°C schadet stark!
* Volle Ausnutzung der Kapazität. Über 80% Nutzung der Nennkapazität ist nicht sinnvoll.
* Leerlauf-Zellspannung sollte nie unter 3.6V liegen oder fallen.

Werden diese 4 Punkte berücksichtigt kann man eine hohe Zyklenanzahl von dem Lipo-Akku erwarten und somit mehr Spaß und Freude daran. 

* Turnigy 2200 mAh 3S Akku:



* iMAX B6AC LiPo Balance Charger:

Da LiPo Akkus mit dem falschen Ladegerät zerstört bzw. brennen/expolodieren können ist die Wahl des Ladegeräts eine wichtige Entscheidung. Hier also nicht zu sehr sparen sonder lieber mal 10€ mehr ausgeben für ein gutes Ladegerät. Wichtig hier ist, dass das Ladegerät eine Balancefunktion besitzt, welche die Spannung in den einzelnen LiPo Zellen gleichmäßig verteilt. Außerdem sollte das Ladegerät nach dem Vollladen automatisch abschalten.

## __Rahmen/Gerüst__:

## __Raspberry Pi B+__:

## __Sensoren__:



* Raspberry Pi B+:

Der Raspberry Pi ist ein Einplatinencomputer von der britischen Rasperry Pi Foundation. Beim Modell B+ stehen 40 GPIO Pins zur Verfügung. Für was ein einzelner Pin steht ist im diesem [Diagramm](https://www.google.de/search?q=J8+Header&rlz=1C1CHBF_deDE712DE712&espv=2&source=lnms&tbm=isch&sa=X&ved=0ahUKEwja2eTjguXSAhUFMJoKHS8dDJEQ_AUIBigB&biw=1536&bih=735#imgrc=1ckeso2zrbzqdM:) zu sehen. Mit dem Raspberry Pi arbeitet man am einfachsten mit einem Linuxsystem wie Ubuntu auf dem Arbeitsrechner, da man hier ein gutes Terminal um sich z.B. per SSH auf den Raspberry Pi zu verbinden. Beim Raspberry Pi an sich bietet sich das Betriebssystem Raspian an (hier das Raspian Jessie Lite). 

* DJI F450 Flame Wheel ARF:

Dieses Kit beinhaltet eine Hauptplatine auf welche die Stromversorgung der Motoren gelötet wird. An diese Platine werden die 4 mitgelieferten Arme montiert. Außerdem beinhaltet das Kit 4 ESC E300 Regler, für die 4 E300 Tuning Motoren (E305 wäre der Nachfolger). Außerdem sind noch passende Schrauben im Set dabei und in meinem Fall war noch ein Landegestell mitinbegriffen. Dieses kann aber auch günstig nacherworben werden.

