# Fehlerbeschreibung
Beim Aufruf der Plattform über [http://127.0.0.1:3000](http://127.0.0.1:3000) erscheint folgende Fehlermeldung:

> Es trat ein Fehler bei der Erstellung der Seite auf.
> Versuchen Sie - falls möglich - diese Seite in wenigen Minuten noch einmal aufzurufen. Sollte diese Fehlermeldung dann erneut erscheinen, bitten wir Sie den Administrator der Plattform zu kontaktieren.

In der Konsole, in der der Rails-Server gestartet wurde, erscheint folgende Meldung:
> Started GET "/" for 127.0.0.1 at 2014-10-08 13:32:53 +0200
>
> ArgumentError (A secret is required to generate an integrity hash for cookie session data. Use config.secret_token = "some secret phrase of at least 30 characters" in config/initializers/secret_token.rb):

# Behebung
Es muss ein Secret-Token wie folgt erstellt und gesetzt werden:
1. `rake secret` (das Generieren dauert etwas)
2. Anlegen von **secret_token.rb** im Verzeichnis **config/initializers/** mit folgendem Inhalt:
3.

 ```ruby
 # 128-Zeichen-langer Secret-Token in Single-Quotes
 RedmineApp::Application.config.secret_token = 'ec79b5ee...'
 ```

Die Datei *secret_token.rb* steht in *.gitignore* und wird daher beim nächsten Commit in das Git-Repository ignoriert.