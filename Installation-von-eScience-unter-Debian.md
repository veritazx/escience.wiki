Auf dieser Seite wird die Installation von eScience und dessen Abhängigkeiten beschrieben. Verwendet wird:

* **Debian** (`SMP Debian 3.16.7-ckt11-1+deb8u3 (2015-08-04) x86_64 GNU/Linux`)
* **Ruby 2.2.1** (`ruby 2.2.1p85 (2015-02-26 revision 49769) [x86_64-linux]`)
* **eScience** mit dem Commit [**424f6bd**](https://github.com/veritazx/escience/commit/424f6bddf845f8e43403c3dfd77e908cfdbc6f71)

# Bekannte Fehler bei der Installation
* Es werden zwei Diff-Patches benötigt um a) im Gemfile den mysql-Adapter nutzen zu können und b) ohne Login die Seite als anonymmer Benutzer aufrufen zu können.
* Ein Login als admin ist nach der Installations **nicht** möglich und endet in einem HTTP 500 Internal Server Error.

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
Im aktuellen Verzeichnis sind zwei Dateien **Gemfile.diff** und **user.rb.diff** anzulegen.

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
