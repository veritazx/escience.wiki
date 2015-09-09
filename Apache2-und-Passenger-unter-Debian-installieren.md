Diese Beschreibung baut auf der Beschreibung [[Installation von eScience unter Debian]] auf. Bis dahin wurde eScience mittels `rails server ...` gestartet und damit standardmäßig WEBrick als Webserver genutzt. Für den Produktiveinsatz ist WEBrick allerdings ungeeignet. Stattdessen wird hier gezeigt, wie man im Produktiveinsatz eScience mit einem Apache2-Server (HTTP-Server) und Passenger (Anwendungsserver) betreibt. Dazu wird das Passenger-Modul für den Apache2 installiert und ein Virtual-Host für die eScience-Anwendung eingerichtet.

Es bleibt zu sagen, dass auch weitere Systemkonfigurationen möglich sind. Passenger selber bringt einen eigenen HTTP-Server mit und kann so auch standalone betrieben werden. Alternativ kann Passenger auch mit einem Nginx-Server betrieben werden. Die [Passenger-Dokumentation](https://www.phusionpassenger.com/library/) bietet hierfür Anleitungen.

# Apache2 Installieren
Falls nicht bereits der Apache2 installiert ist, kann er wie folgt installiert werden:
```
$ sudo apt-get install apache2
```
Ein kleiner Test mit Lynx (falls noch nicht installiert: `sudo apt-get install lynx`) zeigt, ob der Server bereits läuft:
```
$ lynx 127.0.0.1
```
Es sollte die Standardseite *It works!* zu sehen sein.

# Passenger und Apache2-Modul installieren
Passenger ist der Anwendungsserver und das Passenger-Modul dient zum Einbinden in den Apache2. Installiert werden beide über:
```
$ sudo apt-get install -y libapache2-mod-passenger
```
Danach muss das Modul aktiviert und Apache2 neugestartet werden:
```
$ sudo a2enmod passenger
$ sudo service apache2 stop
$ sudo service apache2 start
```

# Konfiguration überprüfen
Mit folgendem Befehl sollte man die Konfiguration von Passenger überprüfen:
```
$ sudo passenger-config validate-install
```
Falls es noch Probleme gibt, dann hilft eine Anleitung diese zu beheben.

# Installationspfad von Ruby herausfinden
Mit dem RVM (Ruby Version Manager) können unterschiedliche Versionen von Ruby auf einem System installiert werden. Die Version, die derzeit genutzt wird (und mit `rails server ...` zuvor ausprobiert wurde), sollte mit
`passenger-config about ruby-command` abgefragt werden. Bei mir sieht das wie folgt aus:
```
$ passenger-config about ruby-command
> passenger-config was invoked through the following Ruby interpreter:
>  Command: /home/oli/.rvm/gems/ruby-2.1.1/wrappers/ruby
>  Version: ruby 2.1.1p76 (2014-02-24 revision 45161) [x86_64-linux]
>  To use in Apache: PassengerRuby /home/oli/.rvm/gems/ruby-2.1.1/wrappers/ruby
>  To use in Nginx : passenger_ruby /home/oli/.rvm/gems/ruby-2.1.1/wrappers/ruby
>  To use with Standalone: /home/oli/.rvm/gems/ruby-2.1.1/wrappers/ruby /home/oli/.rvm/gems/ruby-2.1.1/gems/passenger-5.0.18/bin/passenger start
> ...
```
In meinem Fall ist es also **/home/oli/.rvm/gems/ruby-2.1.1/wrappers/ruby**.

# Virtual-Host anlegen
Für eScience wird ein Virtual-Host angelegt, so dass eScience unter http://escience.foo.com (bitte anpassen) erreichbar ist. Dazu muss eine Datei **escience.conf** (.conf als Dateiendung ist wichtig) im Verzeichnis **/etc/apache2/sites-available** angelegt werden mit folgendem Inhalt:
```
<VirtualHost *:80>
  ServerName escience.foo.com
  DocumentRoot /home/oli/escience/public
  PassengerRuby /home/oli/.rvm/gems/ruby-2.1.1/wrappers/ruby
  RailsEnv production

  <Directory /home/oli/escience/public>
    Options Indexes FollowSymLinks MultiViews
    AllowOverride All
    Allow from all
    Require all granted
  </Directory>
</VirtualHost>
```

Wichtig ist hier, dass der **DocumentRoot** und **Directory** auf das **escience/public** Verzeichnis zeigt. (Im übergeordneten Verzeichnis befinden sich *app*, *config*, *db* etc.). **PassengerRuby** sollte auf das im vorherigen Schritt ermittelte Verzeichnis zeigen (hier */home/oli/.rvm/gems/ruby-2.1.1/wrappers/ruby*).

Diese Konfiguration sorgt dafür, dass bei einem Aufruf von http://escience.foo.com (Port 80 ist Standard) die Anfrage an eScience weitergeleitet wird.

Nun muss der Virtual-Host aktiviert werden:
```
$ sudo a2ensite escience
```
Dabei ist *escience* der Name, der für die .conf-Datei gewählt wurde (hier *escience.conf*).

Hilfreich ist, dass Syntaxfehler mit `sudo apache2ctl -t` finden lassen.

# Testen
Falls die Domain noch nicht registriert wurde, sollte sie in die **etc/hosts**-Datei eingetragen werden. In dem Fall sähe der Eintrag wie folgt aus:
```
127.0.0.1	escience.foo.com
```

Falls nach dem aktivieren des Virtual-Hosts nicht bereits geschehen, sollte der Apache2 nun neugestartet werden:
```
$ sudo service apache2 stop
$ sudo service apache2 start
```

Mit Lynx lässt sich die Seite danach aufrufen (*escience.foo.com* wird zu 127.0.0.1 aufgelöst):
```
lynx escience.foo.com
```
Es ist zu beachten, dass `lynx 127.0.0.1` **nicht** funktioniert.