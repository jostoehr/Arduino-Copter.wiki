[< Home](home)

------

## __Motoren und Propeller__:

![motor.jpg](/images/motor.jpg)

Vorab eine Warnung: die Propeller blades schneiden quasi durch die Luft und heißen nicht umsonst so. Deshalb sollte man immer sehr vorsichtig sein, da ein Propeller auch einem Menschen ernsthafte Verletzungen zufügen kann. Deshalb lieber immer genug Abstand zum Quadrocopter haben und eine Möglichkeit zum wegrennen haben.

Es gibt viele verschieden Variationen von Propellern. Hier ist es schwer zu sagen welches die richtigen sind aber man sollte beachten, dass Propeller und Motoren immer zusammenarbeiten müssen. Für ein Set von Propellern muss also ein Set von Motoren verwendet werden, welche die Propeller sowohl beschleunigen als auch bremsen können. Je leichter der Propeller, desto mehr Motoren können verwendet werden.

Es macht also Sinn ein bereits oft getestetes Set aus Propellern und Motoren zu kaufen. Dabei ist das DJI F450 eine günstige und auch gut bewertete Kombinationen von Benutzern, die bereits mehrere diverse Propeller und Motoren getestet haben.

Die Motoren für Quadrocopter bezeichnet man als "brushless": Beim Brushless-Motor wird die Drehung des Rotors durch zwei Magnetfelder erreicht und ein Regler ersetzt die Kohlebürsten eines Bürsten-Elektromotors der so die Magnetfelder steuert. Der Regler (hier ESC E300) hier ist unbedingt notwendig, da der Brushless-Motor nicht direkt an Gleichspannung betrieben werden kann, sondern er benötigt eine Steuerelektronik, die ein dreiphasen-Wechselfeld erzeugt. 

Brushless-Motoren sind also Drehstrom-Synchronmotoren bei denen die Wicklungen in drei Magnetfelder nacheinander in Gleichspannung gelegt werden. Zur Versorgung des Motors sind drei Außenleiter notwendig über die rotierend Phasen (Strom) geschalten werden. Werden zwei von drei um 120 Grad versetzte Wicklungen unter Strom gesetzt, entsteht ein Magnetfeld, das den Rotor mit Permanentmagneten mitnimmt und in Drehung versetzt. Da die Wicklungen sinusförmig und zeitlich gesteuert um 120 Grad versetzt, unter Strom gesetzt werden, entsteht das „rotierende“ magnetische Drehfeld und der Rotor dreht sich weiter.

Das User-Manual von den Motoren und ESC-Reglern findet man übrigens im GitHub Repository.

* Raspberry Pi B+:

Der Raspberry Pi ist ein Einplatinencomputer von der britischen Rasperry Pi Foundation. Beim Modell B+ stehen 40 GPIO Pins zur Verfügung. Für was ein einzelner Pin steht ist im diesem [Diagramm](https://www.google.de/search?q=J8+Header&rlz=1C1CHBF_deDE712DE712&espv=2&source=lnms&tbm=isch&sa=X&ved=0ahUKEwja2eTjguXSAhUFMJoKHS8dDJEQ_AUIBigB&biw=1536&bih=735#imgrc=1ckeso2zrbzqdM:) zu sehen. Mit dem Raspberry Pi arbeitet man am einfachsten mit einem Linuxsystem wie Ubuntu auf dem Arbeitsrechner, da man hier ein gutes Terminal um sich z.B. per SSH auf den Raspberry Pi zu verbinden. Beim Raspberry Pi an sich bietet sich das Betriebssystem Raspian an (hier das Raspian Jessie Lite). 

* DJI F450 Flame Wheel ARF:

Dieses Kit beinhaltet eine Hauptplatine auf welche die Stromversorgung der Motoren gelötet wird. An diese Platine werden die 4 mitgelieferten Arme montiert. Außerdem beinhaltet das Kit 4 ESC E300 Regler, für die 4 E300 Tuning Motoren (E305 wäre der Nachfolger). Außerdem sind noch passende Schrauben im Set dabei und in meinem Fall war noch ein Landegestell mitinbegriffen. Dieses kann aber auch günstig nacherworben werden.

* iMAX B6AC LiPo Balance Charger:

Da LiPo Akkus mit dem falschen Ladegerät zerstört bzw. brennen/expolodieren können ist die Wahl des Ladegeräts eine wichtige Entscheidung. Hier also nicht zu sehr sparen sonder lieber mal 10€ mehr ausgeben für ein gutes Ladegerät. Wichtig hier ist, dass das Ladegerät eine Balancefunktion besitzt, welche die Spannung in den einzelnen LiPo Zellen gleichmäßig verteilt. Außerdem sollte das Ladegerät nach dem Vollladen automatisch abschalten.