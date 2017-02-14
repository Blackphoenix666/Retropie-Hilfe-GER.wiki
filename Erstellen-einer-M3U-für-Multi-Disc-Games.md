Anleitung zum Erstellen einer *.M3U Datei für Multi-Disc Games

Voraussetzung:	
                *1. Ein PSX Game mit mehreren CD's (.bin+.cue)

		*2. Editor

		*3. Putty (Quelle: www.putty.org)

				

1)	Gesondertes Verzeichnis für die Multi-Disc Games anlegen
	
	1.1)	Putty starten
	
	1.2)	Zum Raspberry connecten
	
	1.3)	Einloggen
			 Standard-Zugangsdaten:
				Username: pi
				Passwort: raspberry
	
	1.4)	"mkdir /home/pi/RetroPie/roms/psx-md" eingeben und mit der Eingabetaste bestätigen
				Bemerkung: "ps-md" ist nur ein Vorschlag. Man kann hier einen beliebigen Namen wählen, nur dann muss dies im weiteren Verlauf auch angepasst werden
	
	ACHTUNG RECALBOX: 	Hier wird ein anderer Pfad benötigt:
							"mkdir /recalbox/share/roms/psx-md"
	



	
2)	Multi-Disc Game in das angelegte Verzeichnis kopieren

3)	Editor öffnen

4)	Pfad zu den *.cue Dateien der einzelnen CD's eintragen im Format "../%Verzeichnis-für-Multi-Disc-Games%/%Dateiname-des-Cue-Files%"
	bsp.: ../psx-md/Colony Wars (G) [SLES-00862] Disc 1.cue
		  ../psx-md/Colony Wars (G) [SLES-00862] Disc 2.cue
		  
5)	Datei mit dem Spielnamen und der Dateiendung .m3u abspeichern
	bsp.: Colony Wars (G) [SLES-00862].m3u
	
6)	*.m3u Datei in das PSX Rom Verzeichnis kopieren

7)	"es_system.cfg" anpassen
	
	7.1) Putty wie in Punkt 1.1 -> 1.3 beschrieben starten
	
	7.2) "es_systems.cfg" kopieren, damit diese nicht beim Update überschrieben wird
	
		7.2.1) "sudo cp /etc/emulationstation/es_systems.cfg /home/pi/.emulationstation/es_systems.cfg" eingeben und mit Eingabetaste bestätigen

	ACHTUNG RECALBOX:  Hier wird auch ein anderer Pfad benötigt:
	
			"cp /recalbox/share_init/system/.emulationstation/es_systems.cfg /recalbox/share/system/.emulationstation/es_systems.cfg"
		
	7.3) "es_system.cfg" mit nano öffnen
	
		7.3.1)	"sudo nano /home/pi/.emulationstation/es_systems.cfg" eingeben und mit Eingabetaste bestätigen
		
	**ACHTUNG RECALBOX:**  Hier wird natürlich dann auch der andere Pfad benötigt:
			 
				"nano /recalbox/share/system/.emulationstation/es_systems.cfg"
				
		
	7.4) Bis zum System Eintrag <fullname>Sony Playstation 1</fullname> runterscrollen
	
	7.5) Bei "<extension>" die Endung ".M3U" und ".m3u" eintragen
			bsp.: <extension>.M3U .m3u %weitere-Dateiendungen%</extension>
	
	7.6) Speichern mit "STRG+x","y" und mit der Eingabetaste bestätigen
	
8)	Retropie neu starten

9)	Fertig