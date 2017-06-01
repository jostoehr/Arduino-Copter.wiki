[< Home](home)

------

# __Grundkonfiguration__:

Da ich auf meinem Arbeitsrechner mit Windows 10 arbeite sind die folgenden Schritte auch für Windows beschrieben.

Um den Raspberry Pi starten zu können wird erst einmal ein Betriebssystem auf der Micro-SD Karte benötigt. Hierfür verwende ich das [Raspian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/). Um dieses Image dann auf die SD Karte zu brennen bietet sich das Programm [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) an. Damit kann auch zu einem späteren Zeitpunkt ein Backup der kompletten SD Karte vorgenommen werden.

Nachdem das Raspian auf die SD Karte kopiert wurde kann der Raspberry gestartet werden (zu Beginn erst mit einem Bildschirm). Das System wird booten und nach einer Weile wird im Terminal der Benutzer und das Passwort abgefragt. Der Benutzername ist standardmäßig "pi" und das Passwort "Raspberry". Wenn das Anmelden fehlschlägt, dann liegt das höchstwahrscheinlich am 'y' im Passwort, da die englische Tastatur eingestellt ist. Einfach mit der Z-Taste anmelden. Nach dem Anmelden wird mit dem Befehl ``` sudo raspi-config ``` die allgemeine Konfiguration für den Raspberry geöffnet. Hier kann man das Passwort ändern aber man sollte vorallem die Localisation Options anpassen, z.B. eine deutsche Tastatur einstellen. (Deutsche Tastatur kann auch mit dem Befehl ``` setxkbmap -layout de ``` eingestellt werden bzw. unter ``` sudo nano /etc/default/keyboard ```). Bei Interface Options muss der SSH Server angeschalten werden um sich auf den Raspberry Remote einloggen zu können. Außerdem kann hier ab der Raspian Version Jessie der Autologin für die Konsole eingestellt werden. Wenn man hier fertig ist sollte ein Neustart durchgeführt werden um die Änderungen wirksam zu machen. Für die Verwendung des 16 Channel PWM Modul muss auch hier der I2C-Bus Support aktiviert werden.

Jetzt ist es wichtig den Raspberry Pi in das WLAN zu bringen. Dazu muss die Datei in /etc/wpa_supplicant/wpa_supplicant.conf um folgende Zeilen erweitert werden:

```
network={
	ssid="IHR WLAN-NAME"
	psk"IHR WLAN-SCHLÜSSEL"
}
```

Nun kann mit den folgenden Befehlen das WLAN ab und wieder angeschalten werden um eine Verbindung herzustellen.

```
sudo ifdown wlan0
sudo ifup wlan0
```

Außerdem erhält man mit dem Befehl "ifconfig" Informationen über die bestehenden Netzwerkverbindungen und kann so die Ip-Adresse die man vom WLAN erhalten hat auslesen. Diese wird benötigt um sich remote auf das Gerät zu verbinden. Für Windows gibt es hier das Programm [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Da sich die Ip-Adresse aber auch bei mehreren Neustarten ändern kann ist es sinnvoll dem Raspberry einen Namen im Netzwerk zu geben. Hierfür wird der "avahi-daemon" benötigt. Dieser wird durch die folgenden Instruktionen installiert und konfiguriert. Sollte beim "insserv" eine Warning durch die Wolfram-Engine enstehen muss diese entfernt werden und der insserv Befehl wiederholt werden.

```
sudo apt-get install avahi-daemon
sudo insserv avahi-daemon
sudo apt-get remove wolfram-engine
```

Nun läuft der Avahi-Daemon aber man muss noch eine Service Datei erstellen um alles funktionsfähig zu machen.
```
sudo nano /etc/avahi/services/multiple.service
```

In die "multiple.service" wird folgender XML-Code eingefügt:
```
<?xml version="1.0" standalone='no'?>
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
        <name replace-wildcards="yes">%h</name>
        <service>
                <type>_device-info._tcp</type>
                <port>0</port>
                <txt-record>model=RackMac</txt-record>
        </service>
        <service>
                <type>_ssh._tcp</type>
                <port>22</port>
        </service>
</service-group>
```

Abschließend wird der Avahi-Daemon noch mit ``` sudo /etc/init.d/avahi-daemon restart ``` neugestartet und MAC bzw. Linux benutzer können sich nun auf den Raspberry Pi mit "ssh pi@raspberrypi.local" verbinden. Für Windows Benutzer fehlt noch die [Bonjour-Software](http://support.apple.com/kb/DL999). Nun kann auch in Putty per "raspberrypi.local" eine Remote Verbindung hergestellt werden. Man kann außerdem den Hostname anpassen um dies kürzer zu machen, es wird also immer per "Hostname".local verbunden.

# __RPi Kernel Modul__:

## Inhalt
<!-- MarkdownTOC -->

- [Kernel Update und Kernel Sourcen](#kernel-update-und-kernel-sourcen)
- [Compiler Tools](#compiler-tools)
  - [Installation von rpi-source](#installation-von-rpi-source)
- [Eigene Kernel Module](#eigene-kernel-module)
  - [GPIO Kernel-Module](#gpio-kernel-module)
  - [Testprogramme](#testprogramme)

<!-- /MarkdownTOC -->


### Kernel Update und Kernel Sourcen

Um den laufenden Kernel sowie die Kernel-Sourcen auf dem Raspberry Pi Target Device zu installieren bietet das Raspbian Linux Distribution die Kommandos:

- _rpi-update_ sowie
- _rpi-source_ 

an.

Mit dem Kommando _rpi-update_ wird der installierte und laufende Kernel auf dem Deivce aktualisiert sowie alle Anpassungen am Bootloader für den neuen Kernel vorgenommen. Nach dem Update muss das System neu gebootet werden. Falls das Kommando auf Ihrer Raspbian Installation (z.B. RASPBIAN JESSIE LITE) noch nachinstalliert werden muss:

>sudo apt-get install rpi-update

Mit dem Kommando _rpi-source_ können Sie die zum laufenden Kernel aktuellen Sourcedateien installieren.

### Compiler Tools

Um die wichtigsten Entwicklungs-Tools auf dem Device zu installieren führen Sie folgendes Kommando aus:
>sudo apt-get install gcc make bc screen ncurses-dev git

#### Installation von rpi-source

Um das Tool rpi-source auf dem Device zu installieren folgen Sie bitte den ["folgenden Schritten"](https://github.com/notro/rpi-source/wiki]).

Durch den Aufruf des _rpi-source_ Kommandos wird der zum laufenden Kernel aktuelle Kernel-Source-Tree geladen und im HOME Verzeichnis ausgepackt sowie die Module für das System konfiguriert. Bevor Sie das Kommando ausführen sollten Sie nach einem Update des Kernels somit das System rebooten. 

Nachdem das Kommando _rpi-source_ ausgeführt wurde befindet sich ein linux/ Verzeichnis im HOME Verzeichnis des Benutzers, welcher das Kommando ausgeführt habt. Ebenfalls sind die /lib/modules/<kernel-version> Verzeichnisse entsprechend verlinkt, sodass Sie eigene Kernel Module entwickeln können.

### Eigene Kernel Module

Wenn Sie obige Schritte erfolgreich ausgeführt haben ist Ihr System für die Treiberentwicklung vorbereitet. Im weiteren erhalten Sie ein Archiv mit Treibercode, den Sie für Ihre Zwecke noch an einigen wenigen Stellen anpassen müssen. 
Nachdem Sie erfolgreich mit dem zugehörigen Makefile das Kernel-Modul compiliert haben, so laden Sie das Modul in den laufenden Kernel mittels des Aufrufs:

> sudo insmod <name>.ko

_kprintf()_ Ausgaben des Kernel-Moduls werden nicht auf der Konsole ausgegeben, sondern können mit dem Programm __dmesg__ auf der Konsole aus dem Kernel Puffer ausgelesen werden.

Um das Modul aus dem Kernel wieder zu entfernen benutzen Sie den Befehl

> sudo rmmod <name>

Der Befehl __lsmod__ zeigt Ihnen alle geladenen Module im laufenden Kernel an.

#### GPIO Kernel-Module

Im Skeleton finden Sie das ["resy_gpio_template"][resy_gpio_template] mit 2 Kernel Modul Dateien und deren Makefiles. Anhand dieser Beispiele können Sie die Ansteuerung der Motoren sowie des Ultraschall Sensors nachvollziehen. Passen Sie den Code entsprechend Ihrer Verschaltung an und benutzen Sie den Code als Ausgangsbasis zum Ansteuern weiterer Sensoren über das GPIO Interface. Weitere Informationen dazu finden Sie in ["diesem Linux Magazin Artikel"][Linux Magazin Artikel].

Die LED's senden Ihre Informationen auf den 4 verbundenen GPIO Ports, müssen somit vom Treiber-Modul nud gelesen werden. Hier bietet es sich an auf Basis der vorhandenen Treiber einen 'Nur-Lese' Treiber zu entwerfen, der die 4 GPIO Werte dann der Anwendung in Form eines 4 Bit Wertes liefert. Denkbar wäre auch sich die Werte über Interrupts liefern zu lassen siehe z.B.   

Das Modul _motor.c_ steuert die beiden Motoren an. Es wird somit eine Gerätedatei für beide Motoren benutzt. Da auf den Motor nur Daten ausgegeben werden ist die _driver\_read()_ Funktion in _motor.c_ ohne Aktion.

Das Modul _ultrasonic.c_ für Ultraschallsensoren dient als Beispiel, um Daten aus der Anwendung über das Modul an die Hardware zu senden also auch zu empfangen.  

Die Funktionen der Treiber:
_driver\_open_ : Wenn das Gerät geöffnet wird (_open()__ Funktion in Ihrer Anwendung) wird diese Funktion vom Kernel aufgerufen. Wir verwenden die Funktionen, um die benötigten GPIO's zu konfigurieren. Je nachdem wie Sie die Geräte angeschlossen haben müssen Sie die _#define_ anpassen (siehe TODO zu Beginn des Quellcodes).

_driver\_close()_ : Die GPIO's werden wieder frei gegeben.

_driver\_read()_ : Daten werden von der Anwendung über das Modul von der Hardware gelesen.

_driver\_write()_ : Daten werden von der Anwendung über das Modul von der Hardware gelesen

_mod\_init() und mod\_exit()_ : Beim Laden des Moduls mittels z.B. __insmod__ sowie beim Entladen des Moduls über __rmmod__ werden die Funktionen aufgerufen