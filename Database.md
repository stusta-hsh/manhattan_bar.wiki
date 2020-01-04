# Datenbankschema

Die Speicherung der Daten dieser Webseite erfolgt in einer MySQL-Datenbank mit folgendem Schema:

## Entitäten
*	__`openstatus`__ enthält Informationen über den Öffnungsstatus des Manhattan
	*	_`DATE`_: Zeitstempel, ab dem der Öffnungsstatus gilt (Schlüssel)
	*	_`STATUS`_: Öffnungsstatus. Mögliche Werte:
		*	`0`: Geschlossen
		*	`1`: Geöffnet (ohne Dachterrasse)
		*	`2`: Geöffnet mit Dachterrasse
*	__`employees`__ enthält alle Mitarbeiter des Manhattan
	*	_`id`_: Identifikator und Schlüssel
	*	_`first_name`_, _`last_name`_, _`display_name`_: Name des Mitarbeiters. Letzteres ist der Spitzname, der öffentlich angezeigt wird. Ist dieser nicht gesetzt, wird der Vorname angezeigt.
	*	_`email`_, _`phone`_, _`birthday`_: selbsterklärend
	*	_`role`_: Stellung des MA im Manhattan. Mögliche Werte:
		*	`0`: "normaler" Mitarbeiter
		*	`1`: Betreiber
		*	`2`: Mitglied des Manhattanausschusses
	*	_`date_employed`_, _`date_last_shift`_, _`total_shifts`_: Daten zur Statistik. Bislang nicht automatisiert.
	*	_`training_0`_, _`training_1`_, _`training_2`_: Wahrheitswerte, ob bereits eine Einarbeitung des MA im jeweiligen Bereich erfolgte. Die Bereiche sind Theke (0), Dachterrasse (1), Küche (2).
	*	_`health_certificate`_: Wahrheitswert, ob der MA eine gültige Erstbelehrung nach ISchG besitzt.
	*	_`buyer`_, _`cleaner`_: Wahrheitswerte, ob der MA die Aufgaben eines Einkäufers oder einer Putzkraft erledigt.
	*	_`comment`_: Kommentarfeld zum MA.
	*	_`active`_, _`deleted`_: Wahrheitswerte, ob der MA aktiv ist oder eine "Pause" macht, bzw. ob er gar nicht mehr arbeitet. Wenn _`active`_ auf `0` gesetzt ist, kann der MA auch nicht (aus Versehen) für eine Schicht eingetragen werden.
*	__`houses`__ enthält die Häuser der Studentenstadt
	*	_`id`_: Schlüssel
	*	_`no`_: Nummer des Hauses nach interner Nummerierung (HSH=9)
	*	_`name`_: Name des Hauses (HSH, MKH, ...)
	*	_`alias`_: Alternativname ("grünes Haus")
	*	_`address`_: Straße und Hausnummer des Hauses

## Beziehungen
*	__wohnt in__ (1:n) zwischen __`employees`__ (1,1) und __`houses`__ (0,*)

	Bildet ab, in wo der Mitarbeiter wohnt.
	*	_`room_number`_: Zimmernummer