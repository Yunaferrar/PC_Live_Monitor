PC LIVE MONITOR – LINUX
=======================

PC Live Monitor liest verschiedene Hardware- und Systemwerte unter
Linux aus und überträgt sie an ein ESP32-Display. Zusätzlich gibt es
ein Dashboard, über das sich eigene Anzeigeprofile und weitere
Einstellungen verwalten lassen.

Damit bei Problemen möglichst viele Informationen vorhanden sind,
werden außerdem laufend Systemdaten gespeichert. Bei einem erkannten
unerwarteten Neustart kann daraus ein Absturzbericht erstellt werden.

In dieser README stehen die wichtigsten Dateien, die Installation und
die Funktionen von PC Live Monitor.


1. WAS LIEGT HIER EIGENTLICH HERUM?
==================================

version.json
------------
In dieser Datei stehen die aktuellen Versionsnummern der einzelnen
Bestandteile. Das Programm kann dort nachsehen, ob es eine neuere
Version gibt.

firmware.bin
------------
Das ist die Firmware für den ESP32. Also das, was auf dem Display
laufen muss, damit es mit PC Live Monitor zusammenarbeitet.

.exe-Dateien
------------
Wenn du Linux benutzt, kannst du die .exe-Dateien einfach ignorieren.
Die sind für Windows gedacht. Du musst hier nichts damit machen.

Linux-Pakete
------------
Die fertigen Installationsdateien findest du bei GitHub unter
"Releases".

Es gibt mehrere Paketformate, weil die verschiedenen Distributionen
leider nicht alle dasselbe verwenden:

- .deb = Ubuntu, Debian und ähnliche Systeme
- .rpm = Fedora und andere RPM-basierte Systeme
- .pkg.tar.zst = Arch Linux und Arch-basierte Systeme

Bitte nimm das Paket, das zu deiner Distribution passt. Das erspart
dir hoffentlich ein bisschen Gefluche im Terminal.


2. DAS RICHTIGE PAKET HERUNTERLADEN
==================================

Öffne auf GitHub den Bereich "Releases" und wähle dort die neueste
Version aus.

Dort liegen die Installationspakete. Die Dateien sind momentan leider
noch nicht besonders hübsch sortiert. Sorry dafür! Ich räume das bei
Gelegenheit noch etwas auf.

Bis dahin ist die Dateiendung dein bester Freund:

- Ubuntu / Debian: .deb
- Fedora: .rpm
- Arch Linux: .pkg.tar.zst

Nicht wundern, wenn mehrere Dateien herumliegen. Nimm einfach das
Paket für dein System.


3. INSTALLATION
===============

UBUNTU / DEBIAN (.deb)
---------------------

Lade die .deb-Datei herunter und öffne ein Terminal im Downloads-Ordner.

Dann:

    sudo apt install ./DATEINAME.deb

"DATEINAME.deb" ersetzt du natürlich durch den Namen der Datei, die du
heruntergeladen hast.

Beispiel:

    sudo apt install ./pc-live-monitor-1.0.7.deb

Zum Deinstallieren:

    sudo apt remove pc-live-monitor

Wenn du zusätzlich die systemweiten Konfigurationsdateien entfernen
möchtest:

    sudo apt purge pc-live-monitor


FEDORA (.rpm)
-------------

Du kannst die .rpm-Datei, sofern deine Desktop-Umgebung das unterstützt,
auch per Doppelklick über die Software-Verwaltung installieren.

Oder du machst es im Terminal:

    sudo dnf install ./DATEINAME.rpm

Beispiel:

    sudo dnf install ./pc-live-monitor-1.0.7.rpm

Zum Deinstallieren:

    sudo dnf remove pc-live-monitor


ARCH LINUX (.pkg.tar.zst)
-------------------------

Ja, Arsch Linux. :D

Lade die passende Datei herunter, öffne ein Terminal im Downloads-Ordner
und installiere sie so:

    sudo pacman -U ./DATEINAME.pkg.tar.zst

Beispiel:

    sudo pacman -U ./pc-live-monitor-1.0.7-1-any.pkg.tar.zst

Zum Deinstallieren:

    sudo pacman -R pc-live-monitor


4. WAS WIRD INSTALLIERT?
========================

pc-live-monitor.service
-----------------------

Das ist der eigentliche Hintergrunddienst. Er kümmert sich darum, die
Daten auf deinem PC auszulesen und mit dem ESP32 auszutauschen.

Der Dienst wird bei der Installation automatisch aktiviert und gestartet.
Er startet danach auch bei jedem Hochfahren des PCs wieder von selbst.

Du musst ihn im Normalfall also nicht von Hand starten. Genau so soll
das sein.


pc-monitor-dashboard
--------------------

Damit öffnest du das Dashboard:

    pc-monitor-dashboard

Dort kannst du eigene Profile erstellen und verschiedene Einstellungen
für dein Display vornehmen. Was genau möglich ist, steht weiter unten
im Abschnitt zum Dashboard.


get_emergencylog
----------------

Mit diesem Befehl holst du die zuletzt vom ESP32 gespeicherten
Sensorwerte ab:

    get_emergencylog

Du kannst den Befehl direkt im Terminal eingeben. Du musst dafür nicht
erst in einen bestimmten Projektordner wechseln.

Die Datei wird hier abgelegt:

    ~/PC_Monitoring/Emergency_Logs

Das Emergency-Log enthält ungefähr die letzten 60 Sekunden an
Sensorwerten, die der ESP32 aufgezeichnet hat.

Das ist vor allem dann hilfreich, wenn kurz vor einem Absturz noch
interessante Werte aufgetreten sind. So hat man wenigstens noch etwas,
womit man bei der Fehlersuche anfangen kann.

Natürlich kann ein Temperatur- oder Spannungswert allein nicht beweisen,
warum der PC abgestürzt ist. Aber er kann ein Hinweis sein.


5. WO FINDE ICH MEINE LOGS?
===========================

PC Live Monitor legt seine Daten in deinem Home-Verzeichnis ab:

    ~/PC_Monitoring/

Darin gibt es mehrere Ordner und eine wichtige Datei.


Emergency_Logs
--------------

Hier landen die vom ESP32 abgerufenen Emergency-Logs mit ungefähr
60 Sekunden an Sensorwerten.

Abholen kannst du sie mit:

    get_emergencylog


System_Logs
-----------

Hier werden Sensor- und Systemdaten laufend gespeichert.

Damit kannst du später nachsehen, wie sich dein PC über einen längeren
Zeitraum verhalten hat. Zum Beispiel, ob die Temperaturen gestiegen
sind, die Auslastung auffällig war oder sich andere Werte verändert
haben.


Crash_Logs
----------

Hier werden Absturzberichte abgelegt, wenn PC Live Monitor einen
unerwarteten Neustart oder ein mögliches Absturzereignis erkennt.

Normalerweise gehören zu einem Bericht zwei Dateien:

- eine .txt-Datei
- eine .csv-Datei

Die beiden Dateien gehören zusammen, erfüllen aber unterschiedliche
Aufgaben:

Die TXT-Datei ist der Bericht, den du direkt lesen kannst. Dort werden
die wichtigsten Informationen zusammengefasst.

Die CSV-Datei enthält die aufgezeichneten Werte in Tabellenform. Die
kannst du zum Beispiel mit LibreOffice Calc öffnen und genauer
durchgehen.


WAS STEHT IN DER TXT-CRASH-DATEI?
---------------------------------

Ich erkläre das hier etwas genauer, weil der Bericht auf den ersten
Blick ziemlich voll aussehen kann.


1) Kopf und Zeitangaben
~~~~~~~~~~~~~~~~~~~~~~

Ganz oben stehen der Titel des Berichts und zwei Zeitangaben:

- Erkannt am: Zu diesem Zeitpunkt hat PC Live Monitor das Ereignis
  beziehungsweise den unerwarteten Neustart erkannt.
- Letzter gespeicherter Status: Das ist der Zeitpunkt der letzten
  verfügbaren Sensor- und Systemaufzeichnung.

Wichtig: "Erkannt am" ist nicht unbedingt die genaue Uhrzeit, zu der
der PC abgestürzt ist. Häufig kann das Programm den vorherigen
unerwarteten Neustart erst bemerken, wenn der PC wieder gestartet ist.


2) Absturzdiagnose
~~~~~~~~~~~~~~~~~~

Hier versucht PC Live Monitor, anhand der verfügbaren Systemmeldungen
eine mögliche Ursache zu finden.

Im Bericht können zum Beispiel eine Bewertung und eine vermutete
Ursache stehen.

Ein Beispiel wäre:

    Bewertung: BESTÄTIGT
    Vermutete Ursache: Kernel Panic in den gespeicherten Kernel-Logs gefunden.

Darunter können die relevanten Meldungen und Suchbegriffe stehen, die
zur Einordnung geführt haben.

Gesucht werden unter anderem Hinweise auf:

- Kernel Panic
- Kernel Oops oder Call Trace
- Segmentation Fault
- Hardware- beziehungsweise Machine-Check-Fehler
- I/O-Fehler von Laufwerken
- mögliche Treiberprobleme

Und hier ist mir eine Sache wichtig: Nur weil irgendwo ein passendes
Schlüsselwort auftaucht, ist die Ursache noch lange nicht bewiesen.
Eine Meldung kann auch ganz normal beim Systemstart erscheinen oder
nur zufällig im Log stehen. Deshalb sollte man sich immer die konkrete
Meldung und den Zusammenhang ansehen.


3) Letzte bekannte Sensor- und Systemwerte
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hier stehen die letzten Werte, die PC Live Monitor vor dem erkannten
Ereignis speichern konnte.

Was angezeigt werden kann, hängt natürlich davon ab, was dein PC und
deine Linux-Treiber überhaupt bereitstellen.

Dazu können gehören:

- CPU-Auslastung und CPU-Temperatur
- RAM-Auslastung, RAM-Temperatur und RAM-Takt
- GPU-Auslastung und GPU-Temperatur
- Download- und Upload-Geschwindigkeit
- Ping und Paketverlust
- LAN- oder WLAN-Verbindung
- Verbindungsgeschwindigkeit und WLAN-Signal
- CPU-Kernspannung
- 12V-, 5V- und 3,3V-Spannung
- Mainboard-Temperaturen
- Mainboard-Lüfterdrehzahlen
- PC-Laufzeit
- erkannte GPU-Modelle
- Mainboard-Modell und BIOS-Version
- Informationen zu angeschlossenen Laufwerken

Wenn ein Wert nicht verfügbar ist, steht dort N/A. Das heißt nicht,
dass direkt etwas kaputt ist. Es bedeutet erstmal nur, dass Linux oder
die Hardware diesen Wert nicht liefern konnte.

Gerade bei Mainboard-Spannungen und Temperaturfühlern muss man
aufpassen: Nicht jeder Sensor ist auf jedem Board gleich benannt oder
eindeutig zuzuordnen. Ich möchte lieber N/A anzeigen, als dir irgendeinen
Wert als 12V-Spannung zu verkaufen, der in Wirklichkeit etwas anderes
ist.


4) Zuletzt erfasste Prozesse
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hier findest du Programme, die bei der letzten Aufzeichnung noch
gelaufen sind.

Je nach verfügbaren Daten werden unter anderem angezeigt:

- Prozessname
- CPU-Auslastung
- RAM-Verbrauch
- Prozess-ID (PID)

Das kann bei der Fehlersuche helfen, wenn du vermutest, dass ein
bestimmtes Programm kurz vorher Probleme gemacht hat.

Aber bitte nicht direkt den erstbesten Prozess verurteilen. Nur weil
Firefox in der Liste steht, ist er nicht automatisch schuld. Auch wenn
man ihm manchmal einiges zutrauen kann. ;)


5) Kernel- und System-Logs
~~~~~~~~~~~~~~~~~~~~~~~~~~

Das ist der längste und technischste Teil des Berichts.

Hier sammelt PC Live Monitor die verfügbaren Linux-Systemmeldungen.
Dazu können Kernelmeldungen, Meldungen vom vorherigen Start und andere
Systemereignisse gehören.

Je nach Situation können dort zum Beispiel auftauchen:

- Kernel-Panic-Meldungen
- Kernel-Oops und Call Traces
- Treiberfehler
- GPU- und USB-Meldungen
- Speicher- und Laufwerksfehler
- Dateisystemfehler
- systemd- und Dienstmeldungen
- sonstige Warnungen und Systemereignisse

Wenn du nach einem bestimmten Fehler suchst, können Begriffe wie
"panic", "oops", "error", "failed", "timeout", "I/O error" oder der
Name eines betroffenen Treibers ein guter Anfang sein.

Aber auch hier gilt: Nicht jede Meldung mit "ERROR" ist gleich ein
Weltuntergang. Entscheidend ist, was genau dort steht und wann es
aufgetreten ist.


DIE CSV-DATEI
-------------

Die CSV-Datei enthält die gespeicherten Daten in Tabellenform.

Du kannst sie beispielsweise mit LibreOffice Calc öffnen. Das ist
praktisch, wenn du mehrere Zeitpunkte miteinander vergleichen und
sehen möchtest, ob sich Temperaturen, Auslastungen oder andere Werte
vor dem Ereignis verändert haben.

Kurz gesagt:
Die TXT-Datei ist zum Lesen und für den schnellen Überblick da.
Die CSV-Datei ist zum Sortieren, Vergleichen und genauer Anschauen da.


session_state.txt
-----------------

Diese Datei speichert Informationen zur aktuellen Sitzung.

Beim nächsten Start vergleicht PC Live Monitor diese Informationen mit
den Daten, die vom ESP32 zurückgemeldet werden.

So kann das Programm Hinweise darauf bekommen, ob die vorherige Sitzung
normal beendet wurde oder ob ein unerwarteter Neustart passiert sein
könnte.

Die Datei gehört also zur Erkennung dazu. Wenn du möchtest, dass diese
Funktion arbeiten kann, solltest du sie nicht einfach löschen.


6. DAS DASHBOARD
================

Das Dashboard ist dafür gedacht, dass nicht jeder das Display genau so
verwenden muss, wie ich es bei mir eingestellt habe.

Du kannst dir eigene Profile anlegen und die Anzeige ein Stück weit
so zusammenstellen, wie du sie haben möchtest.


Eigene Profile
--------------

Du kannst ein neues Profil erstellen, ihm einen Namen geben und
festlegen, welche Seiten auf dem ESP32 angezeigt werden sollen.

Du kannst zum Beispiel:

- bestimmte Informationsseiten anzeigen
- Seiten ausblenden, die dich nicht interessieren
- einstellen, wie schnell die Seiten automatisch wechseln

Wenn du ein Profil speicherst, ist es erstmal nur gespeichert. Aktiv
wird es, wenn du anschließend auf "Übernehmen" klickst.

Die Profile werden lokal auf deinem PC in einer Config-Datei abgelegt.
Sie werden nicht automatisch irgendwo hochgeladen.


Zeitzone
--------

Im Dashboard kannst du außerdem die Zeitzone einstellen, die für die
Anzeige der Zeitstempel in den Logs verwendet werden soll.

Das ist hilfreich, damit die Zeitangaben so angezeigt werden, wie du
sie erwartest.


Dateien und Ordner
------------------

Unten im Dashboard findest du Verknüpfungen zu wichtigen Dateien und
Ordnern von PC Live Monitor.

Damit musst du nicht jedes Mal selbst im Home-Verzeichnis danach
suchen.


7. TOUCH-GESTEN AM ESP32-DISPLAY
================================

Das Display lässt sich mit ein paar Wischbewegungen bedienen.


Seiten wechseln
---------------

Wische nach links oder rechts, um zwischen den Informationsseiten
zu wechseln.


Task-Killer-Menü
----------------

Wische von unten nach oben.

Damit öffnest du das kleine Task-Killer-Menü. Es ist eine Art kleiner
Task-Manager, mit dem du eine Anwendung schließen kannst, wenn sie
sich aufgehängt hat.

Zum Schließen des Menüs verwendest du dieselbe Wischbewegung einfach
noch einmal.


Einstellungsmenü
----------------

Wische von oben nach unten.

Dort kannst du unter anderem:

- die Sprache auswählen
- den Simple-Modus auswählen
- den Advanced-Modus auswählen
- ein eigenes Profil auswählen, das du vorher im Dashboard erstellt
  hast

Zum Schließen wischst du noch einmal von oben nach unten.


Weitere Informationen
---------------------

Wenn das Einstellungsmenü geöffnet ist, kannst du dort von unten nach
oben wischen.

Dann öffnet sich eine zusätzliche Informationsansicht. Dort findest du
unter anderem:

- lokale IP-Adresse
- öffentliche IP-Adresse
- Verschlüsselungsinformationen

Schließen kannst du diese Ansicht über das X.


8. NOCH EIN PAAR HINWEISE
=========================

- Nicht jeder PC kann jeden Sensorwert liefern. Das hängt unter anderem
  vom Mainboard, der CPU, der GPU und den verfügbaren Linux-Treibern ab.
- Wenn ein Wert nicht verfügbar ist, wird N/A angezeigt.
- Die Logs sollen bei der Fehlersuche helfen. Sie können aber nicht
  garantieren, dass jede Absturzursache gefunden wird.
- Ein unerwarteter Neustart ist nicht automatisch eine Kernel Panic.
- Der Hintergrunddienst wird bei der Installation automatisch aktiviert
  und startet beim Hochfahren des PCs.
- Für die Live-Anzeige müssen PC und ESP32 natürlich miteinander
  verbunden sein.

=========================

Ich hoffe wirklich, dass es funktioniert und auch alle möglichen Informationen für dich anzeigen kässt!

Danke fürs testen! 
