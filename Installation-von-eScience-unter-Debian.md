Auf dieser Seite wird die Installation von eScience und dessen Abhängigkeiten beschrieben. Verwendet wird:

* **Debian** (`SMP Debian 3.16.7-ckt11-1+deb8u3 (2015-08-04) x86_64 GNU/Linux`)
* **Ruby 2.2.1** (`ruby 2.2.1p85 (2015-02-26 revision 49769) [x86_64-linux]`)
* **eScience** mit dem Commit [**424f6bd**](https://github.com/veritazx/escience/commit/424f6bddf845f8e43403c3dfd77e908cfdbc6f71)
* **MySQL** als DBMS in der Production-Umgebung (und Sqlite3 in der Development-Umgebung wird hier nicht näher beschrieben)

# Bekannte Fehler bei der Installation
* Es werden zwei Diff-Patches benötigt um a) im Gemfile den mysql-Adapter nutzen zu können und b) ohne Login die Seite als anonymmer Benutzer aufrufen zu können.
* Ein Login als admin ist nach der Installations **nicht** möglich und endet in einem HTTP 500 Internal Server Error.
* Rails mit `rails console` aufzurufen, führt zu einem Fehler: *cannot load such file -- test/unit/testcase (LoadError)*

# Vorbereitung
## Laufende TCP-Server beenden
Bei der Entwicklung läuft eScience typischerweise auf dem TCP-Port 3000.
Mit `fuser -n tcp 3000` kann geprüft werden, ob bereits ein anderer Prozess auf diesem Port einen TCP-Server betreibt. Eine Ausgabe könnte wie folgt aussehen:
```
3000/tcp:             2206
```
Falls, wie im Beispiel, ein Prozess gefunden wird, kann der Prozess mit `kill PID` beendet werden. In dem Fall
```
$ kill 2206
```

## Benötigte Patch-Dateien erstellen
Im **aktuellen Verzeichnis** sind zwei Dateien **Gemfile.diff** und **user.rb.diff** anzulegen.

Inhalt von **Gemfile.diff**:
```Diff
diff --git a/Gemfile b/Gemfile
index 8d30289..ca875fc 100644
--- a/Gemfile
+++ b/Gemfile
@@ -1,6 +1,5 @@
 source 'http://rubygems.org'
 
-gem 'rails', '3.2.13'
 gem 'rails', '3.2.19'
 gem "jquery-rails", "~> 2.0.2"
 gem "i18n", "~> 0.6.0"
@@ -29,6 +28,7 @@ platforms :mri, :mingw do
   end
 end
 
+=begin
 # Database gems
 platforms :mri, :mingw do
   group :postgresql do
@@ -75,6 +75,11 @@ platforms :jruby do
     gem "activerecord-jdbcsqlite3-adapter"
   end
 end
+=end
+
+group :production do
+  gem "mysql2"
+end
 
 group :development do
   gem "rdoc", ">= 2.4.2"

```
Inhalt von **user.rb.diff**:
```Diff
diff --git a/app/models/user.rb b/app/models/user.rb
index 702c711..5b3f64b 100755
--- a/app/models/user.rb
+++ b/app/models/user.rb
@@ -666,7 +666,7 @@ class User < Principal
   def self.anonymous
     anonymous_user = AnonymousUser.find(:first)
     if anonymous_user.nil?
-      anonymous_user = AnonymousUser.create(:lastname => 'Anonymous', :firstname => '', :mail => '', :login => '', :status => 0)
+      anonymous_user = AnonymousUser.create(:lastname => 'Anonymous', :firstname => '', :mail => '', :login => '', :confirm => true, :status => 0)
       raise 'Unable to create the anonymous user.' if anonymous_user.new_record?
     end
     anonymous_user

```

# Installation benötigter Pakete
* `sudo apt-get update`
* `sudo apt-get install curl`
* `sudo apt-get install git`
* `sudo apt-get install imagemagick`
* `sudo apt-get install libpng-dev libjpeg-dev`
* `sudo apt-get install libmagickwand-dev`
* Installation des MySQL-Servers mit `sudo apt-get install mysql-server`. Als root-Passwort ist **test** zu wählen (sollte später geändert werden)
* `sudo apt-get install libmysqlclient-dev`

# Installation des Ruby Version Managers (RVM) und Ruby 2.2.1
Die Installation erfolgt nach dem Artikel [How To Install Ruby on Rails on an Debian 7.0 (Wheezy) VPS using RVM](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-on-an-debian-7-0-wheezy-vps-using-rvm):

* `gpg2 --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3`
* `curl -L get.rvm.io | bash -s stable`
* `source ~/.rvm/scripts/rvm`
* `rvm requirements`
* `rvm install 2.2.1`

# Installation der Ruby Gems
* `rvm 2.2.1`
* `gem update`
* `gem install bundler`
* `gem install rails`
* `gem install rake`
* `gem install mysql2`

# Git Repository klonen
Mit `git clone https://github.com/veritazx/escience.git` wird das vollständige Repository geklont.
Danach sollte die aktuelle Verzeichnisstruktur wie folgt aussehen:
```
$ ls
escience Gemfile.diff user.rb.diff
```
Jetzt muss in das escience Verzeichnis gewechselt und auf den gewünschten Commit rückgesetzt werden:
```
$ cd escience
$ git reset --hard 424f6bddf845f8e43403c3dfd77e908cfdbc6f71
```
Das aktuelle Verzeichnis sollte nun wie ein typisches Ruby on Rails-Projekt aussehen:
```
$ ls
app        db     files    init.sh   plugins   README.rdoc  tmp
config     doc    Gemfile  lib       public    script
config.ru  extra  log      Rakefile  test
```

# Patches installieren
Wir befinden uns im **escience**-Verzeichnis (mit den Unterverzeichnissen *app*, *config*, *db*, etc.). Im übergeordneten Verzeichnis haben wir zuvor zwei Patches (.diff-Dateien) angelegt, die wir wie folgt installieren:

* git apply ../Gemfile.diff
* git apply ../user.rb.diff

Der erste Patch ist dafür da, dass der mysql-Adapter für Active Record genutzt werden kann. Der zweite Patch dient dafür, dass ein anonymer Benutzer erstellt werden kann (für den Besuch der Plattform ohne sich eingeloggt zu haben). Er setzt beim anonymen Benutzer zusätzlich `:confirm => true`, sonst würde er Constraints verletzen.

# Datenbank anlegen
Für die Production-Umgebung (Ruby on Rails unterscheidet u. a. zwischen Development- und Production-Umgebung) nutzen wir den MySQL-Adapter für ActiveRecord. Dazu legen wir eine leere Datenbank an und den Benutzer **escience**, der alle Rechte für diese Datenbank besitzt. Das root-Passwort ist, wenn nicht anders vergeben, **test**.

* Starte MySQL-Server: `sudo service mysql start`
* Anlegen der DB **escience**: `mysql -u root -p -e "create database escience character set utf8"`
* Anlegen des Benutzers **escience**: `mysql -u root -p -e "grant all privileges on escience.* to 'escience'@'localhost' identified by 'test'"`

Danach sollte sich der Benutzer **escience** mit dem Passwort **test** auf der Datenbank **escience** verbinden können.

# Datenbank in eScience konfigurieren
Im Unterverzeichnis **config** befindet sich die Datei **database.yml.example**. Sie muss kopiert und angepasst werden:
```
$ cp config/database.yml.example config/database.yml
```
Wichtig sind für diese Installation die Umgebungen **Production** und **Development**. Für **Production** nehmen wir den MySQL-Adapter. In einem beliebigen Text-Editor, bspw. der Editor von Midnight Commander, wird **database.yml** wie folgt angepasst:
```YAML
production:
  adapter: mysql2
  database: escience
  host: localhost
  username: escience
  password: "test"
  encoding: utf8
```
Hier wird die zuvor erstellte Datenbank **escience** und der Benutzer **escience** mit dem Passwort **test** referenziert. Das Passwort bezieht sich auf den Benutzer **escience** und nicht auf **root**!

Manchmal ist es hilfreich, den selben Adapter auch für die **development** Umgebung zu nutzen, weil dort die Logs ausführlicher sind.

# eScience installieren
* `bundle install`
* `bundle exec rake generate_secret_token`

# Tabellen und der Datenbank erstellen und mit intialen Werten füllen
Die Standardumgebung ist **development**. Wenn der DB-Adapter für **development** nicht der selbe, wie für **production** ist, sollte bei folgenden Schritten explizit immer **production** als Umgebung angegeben werden. Durch folgende Rake-Tasks wird die DB befüllt:

* `rake db:migrate RAILS_ENV="production"` (Redmine-Tabellen anlegen)
* `rake db:migrate_plugins RAILS_ENV="production"` (eScience-Tabellen und Spalten anlegen)
* `rake db:seed RAILS_ENV="production"` (mit intialen Werten befüllen)

Danach sollten die Tabellen angelegt und mit den Werten befüllt worden sein:
```
$ mysql -u escience -p escience -e "show tables"
Enter password:
+-------------------------------------+
| Tables_in_escience                  |
+-------------------------------------+
| ads                                 |
| albums                              |
| appointments                        |
| attachments                         |
| auth_sources                        |
| boards                              |
| ...                                 |
```
```
$ mysql -u escience -p escience -e "select login from users"
Enter password:
+-------+
| login |
+-------+
| admin |
+-------+
```

# Privates Projekt für den Admin anlegen
Unter Windows funktioniert die Installation von eScience nur, wenn für den Admin ein privates Projekt manuell angelegt wird. Da sich `rails console` nicht starten lässt, muss das Projekt manuell in die DB eingetragen werden. Welche Werte dabei für die Spalten **lft** und **rgt** zu vergeben sind, ist mir nicht bekannt. Sie sind angeblich für das Sortieren von Projekten und die Bilden Hierarchie in Redmine zuständig.

```
$ mysql -u escience -p escience -e "insert into projects (name, description, is_public, is_private_project, lft, rgt) values('admin', 'admin', 0, 1, 2, 2);"
$ mysql -u escience -p escience -e "update users set private_project_id = (select id from projects where name='admin') where users.login='admin';"
```

# Starten des Servers
Gestartet wird der Server über:
```
$ rails server -p 3000 -b 127.0.0.1 -e production
```
Danach ist er über [http://127.0.0.1:3000](http://127.0.0.1:3000) aufrufbar.
Der Login für den Administrator ist:

* **admin@example.net** (Benutzername)
* **admin** (Passwort)

Leider kommt es an dieser Stelle zu einem HTTP 500 -- Internal Server Error: *ActionView::Template::Error (undefined method `name' for nil:NilClass):...*