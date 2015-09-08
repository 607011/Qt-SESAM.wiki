# FAQ

**Wo kann ich den Windows-Installer herunterladen?**

Den aktuellen Installer finden Sie auf GitHub unter [https://github.com/ola-ct/Qt-SESAM/releases](https://github.com/ola-ct/Qt-SESAM/releases).

Vergewissern Sie sich nach dem Download, dass die Prüfsumme der heruntergeladenen Datei mit der im Release-Text veröffentlichten übereinstimmt. Die Windows-Shell-Erweiterung [HashCheck](http://code.kliu.org/hashcheck/) hilft Ihnen dabei.

**Ich bin Linux-Nutzer. Gibt es kein Debian-Paket von Qt SESAM, das ich installieren könnte?**

Zurzeit gibt es leider kein Debian-Paket. Es ist aber eines [geplant](https://github.com/ola-ct/Qt-SESAM/issues/19). Bis das fertig ist, müssen Sie [Qt SESAM selbst kompilieren](https://github.com/ola-ct/Qt-SESAM/wiki/Build-for-Linux).

**Wie sieht es mit der Unterstützung von Mac OS X aus?**

Prinzipiell läuft Qt SESAM dank [Qt](http://www.qt.io/) auch unter OS X. Das haben wir aber noch nicht ausführlich getestet. Ein App-Paket befindet sich zumindest gedanklich [in Vorbereitung](https://github.com/ola-ct/Qt-SESAM/issues/17).

**Wo finde ich die Datei, in der Qt SESAM seine Einstellungen speichert?**

Alle Einstellungen speichert das Programm in der Datei "QtSESAM.ini" im Order "ct" unterhalb des Anwendungsdatenverzeichnisses des angemeldeten Benutzers. Unter Windows zeigt der Pfad %APPDATA%/ct dorthin (einfach `%APPDATA%/ct` im Explorer eintippen), unter Linux $HOME/.config/ct.

**Ich habe mit der Anwendung experimentiert und habe viele Testdaten eingegeben. Nun möchte ich die Qt SESAM produktiv einsetzen, aber nicht alle Eingaben von Hand löschen. Gibt es eine Möglichkeit, von Null anzufangen?**

Ja, löschen Sie einfach die Datei mit den Einstellungen (siehe vorangehende Frage).

