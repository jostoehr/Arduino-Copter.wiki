[< Home](home)

------

Da ich auf meinem Arbeitsrechner mit Windows 10 arbeite sind die folgenden Schritte auch für Windows beschrieben.

Um den Raspberry Pi starten zu können wird erst einmal ein Betriebssystem auf der Micro-SD Karte benötigt. Hierfür verwende ich das [Raspian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/). Um dieses Image dann auf die SD Karte zu brennen bietet sich das Programm [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) an. Damit kann auch zu einem späteren Zeitpunkt ein Backup der kompletten SD Karte vorgenommen werden.

Nachdem das Raspian auf die SD Karte kopiert wurde kann der Raspberry gestartet werden (zu Beginn erst mit einem Bildschirm). Das System wird booten und nach einer Weile wird im Terminal der Benutzer und das Passwort abgefragt. Der Benutzername ist standardmäßig "pi" und das Passwort "Raspberry". Nach dem Anmelden wird mit dem Befehl ``` sudo raspi-config ``` die allgemeine Konfiguration für den Raspberry geöffnet. Hier kann man das Passwort ändern aber man sollte vorallem die Localisation Options anpassen, z.B. eine deutsche Tastatur einstellen. Bei Interface Options muss der SSH Server angeschalten werden um sich auf den Raspberry Remote einloggen zu können. Wenn man hier fertig ist sollte ein Neustart durchgeführt werden um die Änderungen wirksam zu machen.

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