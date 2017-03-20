# __Phoenix-Quadrocopter__

Willkommen zum Quadrocopter Wiki!

Bild von dem fertigen Quadrocopter

## Inhaltsverzeichnis

1. [Projektbeschreibung](#1-projektbeschreibung)

2. [Hardware](#2-hardware)

3. [Erste Schritte](#3-erste-schritte)

4. [Software](#4-software)
    
    4.1 [Aufbau](#41-aufbau)
    
5. [Scheduler](#5-scheduler)

6. [Systemtest](#6-systemtest)

7. [Fehlersuche](#7-fehlersuche)

8. [Kritik](#8-kritik)

9. [Ausblick](#9-ausblick)

10. [Anhang](#10-anhang)

    10.1 [Pin Belegung](#101-pin-belegung)


## __1. Projektbeschreibung__
Dieses Projekt entstand aus Eigeninitiative und hat als Ziel den Quadrocopter "Phoenix", der nur durch einen Raspberry Pi B+ gesteuert wird. Dabei ist von meiner Seite eine genaue Einarbeitung in das Thema "Quadrocopter" wichtig, vor allem in Bezug auf das Ansteuern der Motoren durch den Raspberry Pi, da bei normalen Drohnen die Steuerung durch einen geeigneten Flugcontroller erfolgt. Bei dem hier benutzten Kit DJI F450 FlameWheel mit E300 Tuning Regler/Motoren wäre ein passender Flugcontroller das DJI Naza M V2.

Die Entwicklung wird in der Sprache C erfolgen und die Motoren werden durch Treiber angesteuert und nicht durch eine User-Bibliothek. Der Copter soll am Ende bestenfalls voll Realzeitfähig sein, was aber mit einer bestimmten Benutzersteuerung z.B. durch WLAN nicht gewährleistet wäre. Daher kann die Entwicklung auch zu einer vollautonomen Drohne mit Sensoren übergehen.

Zu Beginn werden aber erste Tests durch ein PWM Signal in Python gemacht, da dies am Anfang einiges schneller funktioniert.

## __2. Hardware__
Um ein solches Projekt umzusetzen wird eine geeignete Hardware benötigt und man sollte ein Budget von ca. 250-300€ miteinberechnen.
Die Einkaufsliste, für mein Projekt ist im Folgenden Link zu finden:
* [Einkaufsliste](einkaufsliste)

Genauere Beschreibung einzelner Hardwarekomponenten:
* Raspberry Pi B+:

Der Raspberry Pi ist ein Einplatinencomputer von der britischen Rasperry Pi Foundation. Beim Modell B+ stehen 40 GPIO Pins zur Verfügung. Für was ein einzelner Pin steht ist im diesem [Diagramm](https://www.google.de/search?q=J8+Header&rlz=1C1CHBF_deDE712DE712&espv=2&source=lnms&tbm=isch&sa=X&ved=0ahUKEwja2eTjguXSAhUFMJoKHS8dDJEQ_AUIBigB&biw=1536&bih=735#imgrc=1ckeso2zrbzqdM:) zu sehen. Mit dem Raspberry Pi arbeitet man am einfachsten mit einem Linuxsystem wie Ubuntu auf dem Arbeitsrechner, da man hier ein gutes Terminal um sich z.B. per SSH auf den Raspberry Pi zu verbinden. Beim Raspberry Pi an sich bietet sich das Betriebssystem Raspian an (hier das Raspian Jessie Lite). 

* DJI F450 Flame Wheel ARF:

Dieses Kit beinhaltet eine Hauptplatine auf welche die Stromversorgung der Motoren gelötet wird. An diese Platine werden die 4 mitgelieferten Arme montiert. Außerdem beinhaltet das Kit 4 ESC E300 Regler, für die 4 E300 Tuning Motoren (E305 wäre der Nachfolger). Außerdem sind noch passende Schrauben im Set dabei und in meinem Fall war noch ein Landegestell mitinbegriffen. Dieses kann aber auch günstig nacherworben werden.

* iMAX B6AC LiPo Balance Charger:

Da LiPo Akkus mit dem falschen Ladegerät zerstört bzw. brennen/expolodieren können ist die Wahl des Ladegeräts eine wichtige Entscheidung. Hier also nicht zu sehr sparen sonder lieber mal 10€ mehr ausgeben für ein gutes Ladegerät. Wichtig hier ist, dass das Ladegerät eine Balancefunktion besitzt, welche die Spannung in den einzelnen LiPo Zellen gleichmäßig verteilt. Außerdem sollte das Ladegerät nach dem Vollladen automatisch abschalten.

## __3. Erste Schritte__

### __Raspberry Pi Konfiguration__:
Als erstes sollte eine geeignete Konfiguration des Raspberry Pi vorgenommen werden, da diese für die spätere Entwicklung und auch Kommunikation wichtig ist.
[RPi Konfiguration](rpi-konfiguration)

## __4. Software__

### __4.1 Aufbau__:

## __5. Scheduler__:

## __6. Systemtest__:

## __7. Fehlersuche__:

## __8. Kritik__:

## __9. Ausblick__:

## __10. Anhang__:

### __10.1 Pin Belegung__:

