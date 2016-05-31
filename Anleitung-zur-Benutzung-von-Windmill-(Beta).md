## Informationen zur Benutzung von Windmill

Um Windmill benutzen zu koennen, ist die aktuellste Version des Firefox Web Browsers im Developer Channel noetig, den man sich hier besorgen kann:

https://www.mozilla.org/de/firefox/developer/

Unter anderen Firefoxversionen besteht die Moeglichkeit, dass einige Features nicht richtig funktionieren oder ganz Windmill nicht startet. Der Firefox-Browser ist notwendig, da Windmill mit Hilfe von XUL, XPCOM und saemtlichen Firefox APIs arbeitet.

Um Windmill zu starten, muss man Firefox mit dem ```-app```-Switch ausfuehren und die application.ini (bzw. dem Pfad zu dieser) dahinterstellen, welche sich im Rootverzeichnis des Git Repositories befindet.

Da Windmill keine Logdateien anlegt (da Windmill auch nicht den ganzen Output erhaelt) sollte der Output zu einer Logdatei moeglichst noch manuell hinzugefuegt werden, bspw. ueber ```> windmill.log```. (\*.log Dateien werden vom Repository auch ignoriert) 

Wer moechte, der kann sich auch eine Batchdatei anlegen und einfach mittels:

```batch
@echo off
"path/to/firefox.exe" -app "path/to/Windmill/application.ini" > windmill.log
```

Windmill starten.

Nachdem Windmill das erste Mal so richtig gestartet hat, kann man im Explorer oben auf "New" eine neue Arbeitsumgebung anlegen, ein Clonkverzeihcnis der Liste hinzufuegen oder ein Git Repository anlegen. (/clonen; HTTPS-only)

Windmill benoetigt die Dateien zur Bearbeitung generell entpackt, weshalb das automatisch (zumindest in den Workspaces) passiert.

Es kann die Gefahr bestehen, dass beim Arbeiten mit Windmill je nach dem auch bestimmte Daten verloren gehen, da es sich noch in einer Alpha befindet. Ist bisher aber noch nicht vorgekommen, mit Ausnahme von der Windmill-Konfigurationsdatei. (Wird aber normalerweise schon erkannt und behoben, bevor es auf das Repository kommt)

Windmill funktioniert aktuell nur unter Windows, d.h. es gibt keine wirkliche Unterstuetzung fuer andere Betriebssysteme, da wir uns mit denen nicht auskennen.

Sollten irgendwelche Bugs auftreten, koennen diese hier auf dem Repository im Bugtracker eingetragen werden. Je nach Bug versuchen wir diese dann schnell genug zu loesen.

## Bekannte Fehler bzw. worauf zu achten ist:

- Das Sidedeck (das "zweite Bearbeitungsfenster" in dem Module angezeigt werden) funktioniert im Moment nicht fuer den Meshviewer.
- Der Hovereffekt ueber die Decks ("Bearbeitungsfenster") wird gerne fehlerhaft angezeigt oder verschwinden nicht.
- In der Masterserveranzeige werden manche Runden faelschlicherweise so markiert, als koenne man nicht joinen (obwohl die Ports offen sind)
- Bestimmte Funktionen wie das Verschieben des Fensters sowie das Vergroessern/Verkleinern des Fensters verhalten sich nicht ganz korrekt.
- Das Auswahltool der Imagepreview koennte etwas "rumhakeln" an den Ecken des Bildes
- Kontextmenues bleiben teilweise offen obwohl diese geschlossen sein sollten (gleiches mit untergeordneten Kontextmenues)
- Der BMP-Editor laesst sich aktuell nicht benutzen, da ein Rework ansteht
- Gibt an einigen Stellen Icons die nicht passend zu den Aktionen sind, da sie als Platzhaltericons noch dienen
- Fehlerhaftes Englisch (und fehlende deutsche Uebersetzungen).

### Logs und Bugreports

Sollten Fehler auftreten, die moeglicherweise nicht zu den o.g. hinzugehoeren oder sollten irgendwelche Fehlermeldungen (in der Log) auftreten, dann bitte ich diese (inkl. Log) zu melden. In der Navigation oben rechts ist ein Icon das quasi eine Konsolenanwendung zeigt, klickt man darauf dann erscheint eine Log-Anzeige. Dort werden einige Errors gelogt, die hilfreich sein koennten. Zusaetzlich sollte der Output von Windmill moeglichst auf eine Logdatei umgeleitet werden. (s. oben) Dort koennten noch ein paar weitere Informationen vorhanden sein, die in der integrierten Log-Anzeige nicht aufgelistet werden.

Wenn eine Fehlermeldung auftreten sollte, dann blinkt das o.g. Konsolenicon rot auf. Der Error wird in der Loganzeige dann auch entsprechend hervorgehoben. Manchmal, wenn ein offensichtlicher Fehler passiert, allerdings keine Fehlermeldung zu sehen ist, kann es noetig sein, oben rechts noch ueber das Augen-Icon sich versteckte Fehlermeldungen anzeigen zu lassen. (So werden Fehler sichtbar, die aufgefangen worden sind, d.h. wo normalerweise "Fehler" erwartet werden, aber in Ausnahmefaellen tatsaechliche Fehler auftreten koennten. Koennten insbesondere mit den Dialogen, dem Kontextmenue und mit dem "Spiel hosten"-Modul  auftreten.

### StartupCache

Generell ist es eine gute Idee, den Startup-Cache zu sperren, da sonst ggf. zukuenftige Aenderungen an bestimmten JavaScript-Modulen nicht uebernommen werden, da die gecachte Datei geladen wird. Um das zu sperren, muss folgende Datei:

```
C:/Users/Username/AppData/Local/Windmill/windmill/Profiles/Profilname/startupCache/startupCache.4.little
```

falls vorhanden geloescht werden. Anschliessend (auch wenn keine solche Datei vorhanden ist) sollte eine leere Datei mit dem Namen "startupCache.4.little" erstellt und auf schreibgeschuetzt gesetzt werden.

**Achtung:** Es kann passieren, dass Firefox ein neues Profil anlegt. Dies kann auch unbemerkt passieren. In solchen Faellen muesste man den Startup-Cache nochmal neu sperren. (Hier wird fuer die Beta nach einer Moeglichkeit gesucht, den Benutzer darueber zu informieren) 