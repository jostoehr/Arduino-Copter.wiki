# __DIY Arduino Quadcopter__

Welcome to my Quadcopter Wiki!

--- Pic ---

## Table of Content

1. [Description](#1-description)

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


## __1. Description__

This is a DIY Project to create a selfmade Quadcopter just with an Arduino Uno as well as a RC-Controller. In this case the Arduino completely replaces the flight controller and interacts through a XBee Module with the RC-Controller.

First of all, if you want to try build a DIY drone you should read in the topic quadcopter and what's important to know in relation to Arduino. In the following guide you will find a documentation of my experience during my construction of the drone. There will be also a shopping list and other tools you need, but be forewarned: you should be ready to invest a budget of 500€, if you try to rebuild my drone. 

I decided to use te DJI FlameWheel F450 Kit with the E300 Tuning ESC and Motors. If you don't want to programm your drone but only build itself the DJI Naza M V2 would be a suitable flight controller the naza

I am working with the Arduino IDE and the Sketches and Librarys are written in a mix of C and C++. In the end, the copter should be as real-timely as possible.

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

