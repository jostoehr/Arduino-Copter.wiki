# __DIY Raspberry Pi Quadrocopter__

Willkommen zum Quadrocopter Wiki!

Bild von dem fertigen Quadrocopter

## Inhaltsverzeichnis

1. [Projektbeschreibung](#1-projektbeschreibung)

2. [Einleitung](#2-einleitung)

3. [Hardware](#3-hardware)

	3.1 [Beschreibung wichtiger Hardwarekomponenten](#31-beschreibung-wichtiger-hardwarekomponenten)

4. [Erste Schritte](#4-erste-schritte)

5. [Zusammenbau](#-zusammenbau)

5. [Software](#5-software)
    
    5.1 [Aufbau](#51-aufbau)
    
6. [Scheduler](#6-scheduler)

7. [Systemtest](#7-systemtest)

8. [Fehlersuche](#8-fehlersuche)

9. [Kritik](#9-kritik)

10. [Ausblick](#10-ausblick)

11. [Anhang](#11-anhang)

    11.1 [Pin Belegung](#111-pin-belegung)


## __1. Projektbeschreibung__

Dieses Projekt entstand aus Eigeninitiative und hat als Ziel einen Quadrocopter, der nur durch einen Raspberry Pi B+ gesteuert wird. Vor allem habe ich dieses Projekt aber begonnen, da mein Raspberry Pi ca. 2 Jahre lang nutzlos rumlag und ich kein cooles "einfaches" Projekt fand. Also hab ich mir gedacht, warum keine richtige Herausforderung beginnen. Als ich dann bei einer IT-Zeitschrift herausgefunden habe, dass es bereits Projekt (Quadrocopter von Andy Baker) gibt, bei denen nun ein Raspberry Pi einen Quadrocopter ohne Flugcontroller steuert stand meine Entscheidung schnell fest. Dabei muss ich dazusagen, dass ich mit Motoren und diverse Sensoren ansteuern bereits Erfahrungen gemacht habe, aber keine Ahnung hatte wie ich einen Quadrocopter umsetzen soll.  

Von meiner Seite aus ist also eine genaue Einarbeitung in das Thema "Quadrocopter" wichtig, vor allem in Bezug auf das Ansteuern der Motoren durch den Raspberry Pi, da bei normalen Drohnen die Steuerung durch einen geeigneten Flugcontroller erfolgt. Bei dem hier benutzten Kit DJI F450 FlameWheel mit E300 Tuning Regler/Motoren wäre ein passender Flugcontroller das DJI Naza M V2.

Die Entwicklung wird in der Sprache C erfolgen und die Motoren werden durch Treiber angesteuert und nicht durch eine User-Bibliothek. Der Copter soll am Ende bestenfalls voll Realzeitfähig sein, was aber mit einer bestimmten Benutzersteuerung z.B. durch WLAN nicht gewährleistet wäre. Daher kann die Entwicklung auch zu einer vollautonomen Drohne mit Sensoren übergehen.

Zu Beginn werden aber erste Tests durch ein PWM Signal in Python gemacht, da dies am Anfang einiges schneller funktioniert.

Noch eine Sache: ich habe meinem Quadrocopter den Namen "Phoenix" gegeben und werde diesen hier in dem Guide auch statt "der Quadrocopter" verwenden.

## __2. Einleitung__

Dieses Wiki bzw. dieser Guide ist eine Anzahl von Instruktionen wie man richtig einen Quadrocopter selber baut. Da aber ein solches Thema auch sehr komplex und aufwändig ist, werde ich nur bei bestimmten Themen in die Tiefe gehen und vor allem die Aspekte bei denen ich selbst die größeren Probleme hatte näher ins Auge fassen. Vor allem aber sind hier viele Richtlinien zu finden, wie zum Beispiel Hardware und Software zusammen agieren.

Im Endeffekt will ich mit diesem Guide genug Informationen vermitteln, dass du das Prinzip eines Quadrocopters verstanden hast und diesen selbst mit Spaß und Erfolg nachbauen kannst.

## __3. Hardware__

Um ein solches Projekt umzusetzen wird eine geeignete Hardware benötigt und man sollte ein Budget von ca. 250-300€ miteinberechnen.
Die Einkaufsliste, für mein Projekt ist im Folgenden Link zu finden:

* [Einkaufsliste](einkaufsliste)

### __3.1 Beschreibung wichtiger Hardwarekomponenten__:

Vor allem bei den einzelnen Hardwarekomponenten ist das Verständnis wie sie funktionieren und zusammenhängen sehr wichtig, da darauf später auch die Software aufbaut.
Somit beschreibt der folgende Artikel alle wichtigen Komponenten eines Quadrocopters.

* [Hardwarekomponenten](hardwarekomponenten)

## __4. Erste Schritte__

### __Raspberry Pi Konfiguration__:
Als erstes sollte eine geeignete Konfiguration des Raspberry Pi vorgenommen werden, da diese für die spätere Entwicklung und auch Kommunikation wichtig ist.

* [RPi Konfiguration](rpi-konfiguration)

## __5. Zusammenbau__

Da das detaillierte Beschreiben des Zusammenbaus hier zuweit führen würde verweise ich gerne auf das Youtube-Tutorial von Arthur Konze. Dieses hat mir sehr weitergeholfen und ich habe mich daran orientiert. Im folgenden Artikel sind aber noch ein Paar Tipps und Tricks aufgeführt, die in bestimmten Situation hilfreich sein könnten.

* [Tipps und Tricks - Zusammenbau](zusammenbau)

## __5. Software__

### __5.1 Aufbau__:

## __6. Scheduler__:

## __7. Systemtest__:

## __8. Fehlersuche__:

## __9. Kritik__:

## __10. Ausblick__:

## __11. Anhang__:

### __11.1 Pin Belegung__:

