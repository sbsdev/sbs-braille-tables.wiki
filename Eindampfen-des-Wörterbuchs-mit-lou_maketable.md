Mit Einführung der neuen Brailleschriftsystematik haben wir 2018 auf
Pattern-gestützte Übersetzung gewechselt. Damit die Whitelist
möglichst klein bleibt und die Übersetzungsvorschläge neuer Wörter
laufend besser werden, empfiehlt es sich, die Patterns periodisch von
`lou_maketable` neu generieren zu lassen.

# Anpassungen am Wörterbuch

Das WB berücksichtigt seit einiger Zeit auch Wörter mit
Wortersatzstrichen/Ellipsen und verwendet hierfür das Zeichen \x250A
sowohl in Schwarzschrift als auch in Braille (zum Teil fehlen diese
Zeichen noch, vor allem in Vollschrift; muss überprüft werden). Bei den
Homographen fehlt das Zeichen in Braille und sollte wohl (manuell)
nachgerüstet werden, um nicht auf zwei unterschiedlichen Gleisen zu
fahren.

# Dictionary-Dump (.csv-Dateien) vorbereiten

2018 habe ich im .csv auf "H"-Zeilen (Homograph) das vom DaisyProducer
gelieferte Zeichen | (\x7C) durch \x250A ersetzt und in den
Braille-Spalten ein "x" an der Position des Kürzungsverbots ergänzt
(vgl. oben). Bei Wortersatzstrichen/Ellipsen sollte in Braille das
gleiche Zeichen im .csv stehen.

Für name und place ein eigenes "abgespecktes" .csv erstellen (Auswahl
via `submit_rows_sbs.py` funktioniert nicht: Absturz wegen "zu tiefer
Rekursion" ...) und die "p" und "P" resp. "n" und "N" mit "*" ersetzen.

Bei place auch alle names aufnehmen (ausser diejenigen, bei denen eine
der folgenden Regeln "beissen" würde), allfällige Doubletten entfernen:

```
begword    über 2-1256                 #  ,8  #
begword    unter 2-256                 #  ,/  #
begword    vor 2-26                    #  ,?  #
nocross    deutsch 145-156             #  D5  #
begword    groß 1245-2346              #  G^  #
begword    gross 1245-2346             #  G^  #
endword    platz 1234-1356             #  PZ  #
endword    platzes 1234-1356-123456    #  PZ%  #
endword    weg 2456-1245               #  WG  #
endword    wegs 2456-1245-234          #  WGS  #
```
# Basistabellen für `lou_maketable`

Patterns werden aufgrund der Liblouis-Basistabellen generiert.
Basistabellen sind Kopien der aktuellen Tabellen, also:

- sbs-de-g1-core.mod -> sbs-base_g1.ctb
- sbs-de-g2-core.mod -> sbs-base_g2.ctb
- sbs-de-g2-name.mod -> sbs-base-g2-name.ctb
- sbs-de-g2-place.mod -> sbs-base-g2-place.ctb

Die in den .mod-Dateien enthaltenen includes müssen entfernt (oder
auskommentiert) werden, z.B.:
```
#include sbs-de-g2-core-patterns.dic
```
Zusätzlich werden folgende LibLouis-Tabellen gebraucht:
- sbs.dis  :  Beachte hier das "x" (Kürzungsverbot, s. oben)
- sbs-apos.cti
- sbs-de-accents.cti
- sbs-de-core6.cti

Die Tabellen `sbs-contractions_g1.ctb` und `sbs-contractions_g2.ctb`
haben nur temporäre Bedeutung. Allfällige "word"-Ausnahmeregeln landen
hier, sie gehören am Schluss in die Basis-Tabelle.

# `lou_maketable` laufen lassen.

Gemäss `readme.org`, am besten separate configs für g1, g2, g2name,
g2place.

# Diverses

Exotische Ausnahmeregeln am Ende der Kurzschrift-Tabelle: Einige dieser
Wörter sollten vielleicht besser "lokal" gesetzt resp. aus dem WB
entfernt werden.

Bei der letzten WB-Überarbeitung 2018 habe ich sämtliche mit "ß"
geschriebenen Wörter zusätzlich in der Schreibweise mit "ss"
aufgenommen, um die Schweizer Schreibweise besser abzudecken.

Die von DP momentan verwendete Liblouis-Version akzeptiert nur die
einfache Form des von `lou_maketable` verwendeten Opcodes `nocross`,
resp. `nocross always`. In Zukunft liesse sich die Basistabelle mit
z.B. `nocross begword` etc. verfeinern und damit eine noch bessere
Übersetzung erzielen. Ich werde die Kurzschrift-Basistabelle in dieser
Hinsicht mit Mischa noch anschauen.

Der ganze Eindampf-Prozess liesse sich wahrscheinlich weitgehend
automatisieren.


12.03.21 / cw
