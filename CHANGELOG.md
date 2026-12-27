# Änderungen

Alle Versionen des Baggel Clients, die neueste zuerst. Der Launcher aktualisiert sich selbst.
Dateien zu jeder Version liegen unter [Releases](https://github.com/Phantom8174/baggel-releases/releases).

## Die wichtigsten Schritte

| Version | Neu | Kurz gesagt |
|---|---|---|
| [0.1.60](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.60) | **Neue Minecraft-Versionen** | 1.21.10 und 26.4.1, dazu eine Konsole mit Live-Anzeige |
| [0.1.57](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.57) | **Lebendige Startseite** | Deine Figur schaut dem Mauszeiger nach, macht Emotes und schläft ein |
| [0.1.56](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.56) | **Absturz-Hilfe** | Grund, Lösung und „Automatisch beheben“ |
| [0.1.54](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.54) | **Neues Design** | Launcher und Spiel im Minecraft-Stil, der Umbau begann mit 0.1.52 |
| [0.1.45](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.45) | **Import** | Umzug aus Lunar, NoRisk, Modrinth App und Minecraft |
| [0.1.29](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.29) | **Capes** | Galerie, Editor und animierte Capes |
| [0.1.25](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.25) | **Eigene Server** | Paper, Fabric, Vanilla und später NeoForge mit eigener Adresse |
| [0.1.21](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.21) | **Modpacks** | Von Modrinth oder als Datei |
| [0.1.18](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.18) | **Themes** | Sieben Designs für Launcher und Spiel |
| [0.1.13](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.13) | **Mods ohne Neustart** | Mitten in der Welt installieren und umschalten |
| [0.1.10](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.10) | **Baggel-Online** | Einstellungen pro Account |
| [0.1.8](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.8) | **Mehrere Spiele** | Verschiedene Profile gleichzeitig spielen |

## Alle Versionen

### 27. Dezember 2026

#### [0.1.67](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.67) · Schnellerer Spielstart, sparsamerer Launcher

- Minecraft startet schneller: Eine langsame Windows-Abfrage läuft jetzt im Hintergrund, statt den Start aufzuhalten
- Der Launcher braucht weniger Leistung: Ist gerade niemand da, schläft die Figur ein und das Bild hält kurz danach an. Eine Mausbewegung weckt es sofort
- Das HUD im Spiel wird schneller berechnet, besonders auf Servern mit Scoreboard

### 26. Dezember 2026

#### [0.1.66](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.66) · Versionswechsel und Konsole repariert

- Behoben: Wer beim Starten die Minecraft-Version umgestellt hat, bekam die falschen Mods und das Spiel stürzte ab. Der Start behält jetzt seine Version, die neue gilt ab dem nächsten Start
- Behoben: Läuft ein Profil noch mit einer anderen Version, kommt ein Hinweis statt eines Absturzes
- Neu: Durcheinandergeratene Profile werden beim Start erkannt und repariert
- Konsole: Anzeigen überlappen bei kleinem Fenster nicht mehr, und das Mitscrollen schaltet sich nicht mehr von selbst ab
- Konsole: Sofortige Abstürze werden richtig angezeigt

#### [0.1.65](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.65) · Installer jetzt auch auf Englisch

- Neu: Installer, Update-Fenster und Deinstallation gibt es auf Deutsch und Englisch. Auf einem deutschen Windows sind sie deutsch, bei allen anderen Sprachen englisch

#### [0.1.64](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.64) · Installer erkennt eine vorhandene Installation

- Neu: Ist Baggel schon installiert, zeigt der Installer deine Version und bietet „Aktualisieren“ oder „Neu installieren“ an
- Neu: Der Installer warnt dich, wenn du schon eine neuere Version hast
- Eine gelöschte Desktop-Verknüpfung kommt beim erneuten Installieren nicht mehr ungefragt zurück

#### [0.1.63](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.63) · Installer und Updates im Baggel-Design

- Neu: Installer und Deinstallation sehen jetzt aus wie der Launcher. Beim Installieren füllt sich der Bagel, und es gibt nur noch eine Startseite mit Desktop-Verknüpfung und Ordnerwahl
- Neu: Auch Updates laufen in diesem Fenster, danach startet der Launcher von selbst neu
- Neu: Findet der Launcher ein Update, zeigt ein Fenster, was sich ändert. Mit „Später“ bleibt links nur ein kleiner Hinweis stehen
- Neu: Klappt ein Update nicht, siehst du den Grund und kannst es gleich noch einmal versuchen
- Beim Deinstallieren bleiben deine Profile und Welten auf dem PC

#### [0.1.62](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.62) · Unpassende Mods werden automatisch ausgeschaltet

- Mods, die es für die Minecraft-Version deines Profils nicht gibt, sind jetzt immer aus und lassen sich nicht einschalten
- Eigene .jar-Dateien für eine andere Minecraft-Version werden ebenfalls ausgeschaltet, statt den Spielstart zu verhindern
- Was vorher an war, geht von selbst wieder an, sobald es eine passende Version gibt oder du die Minecraft-Version zurückstellst
- Mit dem ✕ neben einer automatisch ausgeschalteten Mod bleibt sie dauerhaft aus
- Auch das Mod-Menü im Spiel zeigt solche Mods als „Automatisch aus“

#### [0.1.61](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.61) · Mods ohne passende Version sind jetzt klar markiert

- Neu: Wechselst du die Minecraft-Version, sind Mods, die es dafür noch nicht gibt, ausgegraut und stehen in einer eigenen Gruppe. Eingeschaltete lädt der Launcher von selbst, sobald es eine passende Version gibt.
- Neu: Auch ausgeschaltete und empfohlene Mods zeigen, ob es sie für deine Version gibt, ebenso die Mod-Seiten und die Mod-Liste im Spiel
- Neu: Der Launcher warnt dich, wenn eine eigene .jar-Datei für eine andere Minecraft-Version gebaut ist
- Behoben: Ohne Internet galten beim Versionswechsel alle Mods als nicht verfügbar
- Behoben: Nach „Updates suchen“ blieb eine Mod als nicht verfügbar markiert, obwohl es sie inzwischen gab

#### [0.1.60](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.60) · Neue Minecraft-Versionen: 1.21.10 und 26.4.1, Konsole mit Live-Anzeige

- Neu: Baggel läuft jetzt auch mit Minecraft 1.21.10 und 26.4.1. Wähle die Version einfach beim Profil aus.
- Neu: Die Konsole zeigt live Spielzeit, RAM und CPU und hat einen Knopf „Spiel beenden“
- Bei 1.21.10 wirken neu installierte oder umgeschaltete Mods erst nach einem Neustart des Spiels
- Bei 26.4.1 ordnest du Wegpunkte für Unterwelten auf Servern von Hand zu, weil die Server den Welt-Seed nicht mehr senden
- Behoben: Der Schalter für den Nebel am Rand der Sichtweite hat nicht richtig funktioniert

### 25. Dezember 2026

#### [0.1.59](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.59) · Figur auf der Startseite: Augenlider in exakter Hautfarbe

- Behoben: Die geschlossenen Augen hatten eine andere Farbe als die Haut. Jetzt passen sie genau.
- Behoben: Beim Drehen der Figur konnte man unter die Augenlider schauen
- Intern: Der Launcher wird jetzt mit Java von Azul Zulu gebaut

### 24. Dezember 2026

#### [0.1.57](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.57) · Startseite lebt: deine Figur bewegt sich, die Landschaft auch

- Deine Figur auf der Startseite schaut deinem Mauszeiger hinterher, blinzelt und macht ab und zu Emotes wie Winken, Tanzen oder Salutieren
- Verlässt die Maus das Fenster oder wechselst du zu einem anderen Programm, setzt sie sich hin und schläft ein. Kommst du zurück, wacht sie auf.
- Klick sie an, dann reagiert sie. Startest du das Spiel, läuft sie los.
- Die Landschaft dahinter lebt: Wolken ziehen, der Wind bewegt Gras und Blätter, und während die Figur schläft, wird es Nacht mit Sternen und Glühwürmchen
- Augen werden bei den meisten Skins automatisch erkannt, auch wenn sie verschieden hoch sitzen oder verschieden aussehen
- Beides lässt sich in den Design-Einstellungen unter „Startseite“ einzeln ausschalten. Während du spielst, zeichnet der Launcher im Hintergrund weniger, damit dein Spiel die Leistung behält.

### 19. Dezember 2026

#### [0.1.56](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.56) · Absturz-Hilfe mit Auto-Fix, Suche in deinen Mods, Streamer-Schutz

- Stürzt Minecraft ab, zeigt der Launcher jetzt Grund und Lösung. „Automatisch beheben“ erledigt vieles gleich selbst, z. B. die schuldige Mod ausschalten oder mehr Arbeitsspeicher geben, und startet das Spiel neu.
- Im Spiel kannst du „Meine Mods“ durchsuchen und von dort direkt auf Modrinth weitersuchen
- Mod Menu zeigt sofort an, wenn du im Spiel eine Mod hinzufügst, ausschaltest oder entfernst
- Streamer-Schutz: Ist das Modul „Server-IP“ aus, steht die Adresse auch im Pausenmenü und im Schnellbeitritt nicht mehr
- Sprache im Baggel-Menü: DE und EN als zwei Knöpfe, der aktive ist hervorgehoben
- Hotwire wird als nicht kompatibel angezeigt, weil Baggel Mods schon selbst im laufenden Spiel ein- und ausschalten kann
- Behoben: Baggel-Capes verschwanden, wenn man Wavey Capes im Spiel ausgeschaltet hat
- Behoben: Esc im Hauptmenü führte manchmal in das Hauptmenü von Minecraft

#### [0.1.55](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.55) · Launcher: mehr Platz und abgestufte Schriftgrößen

- Schrift in Stufen: Namen und Menü normal, Knöpfe und Beschreibungen etwas kleiner, Versionen und Marken klein. So wirkt alles weniger gequetscht.
- Das Fenster startet größer und passt sich kleinen Bildschirmen an
- Mod-Liste aufgeräumt: Name, Version und Marke stehen in einer Zeile, ein grüner Haken zeigt die passende Minecraft-Version
- Knöpfe bei „Deine Mods“ und beim Profil stehen wieder in einer Reihe
- Neuigkeiten sind auch im kleineren Fenster ganz zu sehen

#### [0.1.54](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.54) · Launcher im Minecraft-Stil, Neuigkeiten direkt vom Baggel-Team

- Der Launcher sieht jetzt aus wie das Menü im Spiel: eckige Flächen mit festem Rahmen, Knöpfe mit dunkler Unterkante und die Minecraft-Schrift. Das Layout bleibt gleich.
- Alle Themes färben jetzt auch Rahmen, Knöpfe und Felder mit. Eigene Farben bleiben erhalten.
- Die Schrift bleibt auch im Vollbild und bei größerer Windows-Skalierung scharf.
- Neuigkeiten auf der Startseite kommen jetzt auch direkt vom Baggel-Team, ohne dass du auf ein Update warten musst. Manche haben einen Knopf „Mehr erfahren“.
- Nehmen wir gerade keine neuen Wünsche oder Capes an, steht der Grund jetzt im Launcher. Bei Wünschen zeigt ihn auch das Spiel.
- Behoben: Im kleinen Fenster war der Knopf „Mods-Ordner“ abgeschnitten.

#### [0.1.53](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.53) · Ingame-Design: eckig und mit Minecraft-Schrift

- Baggel-Menüs, HUD-Editor und Hauptmenü mit festen Pixelkanten statt Rundungen
- Minecraft-Schrift mit Schatten in allen Menüs, Titel in kräftiger Pixelschrift
- Symbole, Schalter und Regler als Pixelgrafik, eingeschaltete Module sind in deiner Hauptfarbe umrahmt
- Minecrafts Knöpfe, Regler, Textfelder, Haken, Tooltips und Meldungen im selben Stil
- HUD-Kästen sind wieder eckig, Modul-Bilder neu aufgenommen
- Sprache wechselt jetzt mit einem einzigen Knopf (DE/EN)
- Eigene Farben und Themes bleiben erhalten, die Einstellung „Schrift“ entfällt

#### [0.1.52](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.52) · Neues Design für Launcher und Spiel, besserer HUD-Editor, Menü-Tasten

**Launcher**

- Neues, ruhigeres Design mit Seitenleiste und neuen Schriften, dazu ein eigenes Layout für große Fenster
- Neue Startseite: großes Bild, gewähltes Profil, Profil wechseln, dein Skin und Neuigkeiten mit Bildern
- Festes Profil „Standard“ zum Kopieren (Sodium, EntityCulling, Mod Menu); dein bisheriges Standard-Profil heißt jetzt „Mein Profil“
- Skins: Der Skin deines Accounts ist direkt geöffnet, dazu „Neuen Skin erstellen“

**Im Spiel**

- Alle Baggel-Menüs im neuen Design, mit großen Bildern auf den Modul-Karten
- Minecrafts Knöpfe, Regler, Textfelder und Tooltips passend dazu (runde, dunkle Flächen)
- HUD-Editor: alle Elemente rasten ein, Liste zum Ein- und Ausschalten, Rückgängig/Wiederholen, Verschieben mit den Pfeiltasten, kleine verschiebbare Leiste
- Tastenbelegung: Tasten, die nur in Menüs wirken (z. B. in JEI), gelten nicht mehr als doppelt belegt
- Das Baggel-Logo wird nicht mehr eingefärbt

**Behoben**

- Absturz beim Start mit aktuellem JEI auf Minecraft 26.2

### 18. Dezember 2026

#### [0.1.51](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.51) · Pakete gesammelt übernehmen, neue Lade-Animation

- **Pakete & Shader im Spiel:** erst alles auswählen oder sortieren, dann mit „Übernehmen“ auf einmal laden
- **Skin-Editor:** mit deinem Minecraft-Account verknüpft. „Als Skin verwenden“ lädt den Skin auf Wunsch auch zu Mojang hoch.
- Neue Lade-Animation mit Pixel-Bagel an allen Stellen im Launcher und im Spiel
- Profile lassen sich direkt aus der Liste starten
- Die Konsole kann sich nach erfolgreichem Start selbst schließen
- Bessere Darstellung im Vollbild

#### [0.1.50](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.50) · Import aus NoRisk: Mods deiner Profile kommen mit

- Beim Import aus dem NoRisk Client übernimmt Baggel jetzt auch die Mods aus deinen NoRisk-Launcher-Profilen
- Gelesen werden nur Profile und Mod-Listen, nie Accounts oder Anmeldedaten

#### [0.1.49](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.49) · Suche im Import-Fenster

- Neues Suchfeld für Clients und Profile, praktisch bei vielen gefundenen Profilen

#### [0.1.48](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.48) · Der Reiter „Mods“ heißt jetzt „Profile“

- Der Name passt besser: Dort findest du Profile, Mods, Modpacks, Ressourcenpakete und Shader

#### [0.1.47](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.47) · Import: Welten, Mod-Einstellungen, Screenshots, Skins und mehr

- **Launcher:** übernimmt Einzelspieler-Welten (gleichnamige Welten bleiben erhalten), Einstellungen der mitgenommenen Mods, Screenshots und gespeicherte Lunar-Skins
- **Spiel:** übernimmt Fadenkreuze aus Lunar und NoRisk, Chat-Einstellungen aus NoRisk und Auto-Texte samt Taste
- HUD-Texte haben jetzt je Element eigene Farben und einen eigenen Hintergrund, auch diese kommen beim Import mit
- Vorhandene Einstellungen werden nie überschrieben, Anmeldedaten nie gelesen

#### [0.1.46](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.46) · Time Changer und Weather Changer

- **Time Changer:** feste Uhrzeit oder Zeitraffer, nur bei dir sichtbar
- **Weather Changer:** klar, Regen, Gewitter oder Schnee, nur bei dir sichtbar
- Der Import übernimmt mehr aus Lunar und NoRisk: Damage Tint, TNT-Countdown, Custom F3, Sound-Mixer, GUI-Größen, Hurtcam, Zoom, Freelook, Fullbright, Nametags, Motion Blur und weitere

#### [0.1.45](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.45) · Umziehen leicht gemacht: Import aus anderen Clients

- „Aus anderem Client importieren“ findet Lunar Client, NoRisk Client, Modrinth App und das normale Minecraft auf deinem PC
- Übernimmt Tasten, Spieleinstellungen, Ressourcen- und Shaderpakete, Mods, Serverliste, Wegpunkte sowie HUD und Module
- **Wegpunkte je Welt:** Gleichnamige Einzelspieler-Welten teilen sich keine Wegpunkte mehr
- **Wegpunkte auf Servern:** Baggel erkennt Unterwelten, du kannst sie umbenennen und zwischen ihnen wechseln

### 12. Dezember 2026

#### [0.1.44](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.44) · HUD: kleiner, genauer, immer im Bild

- HUD-Elemente lassen sich bis auf 20 % verkleinern, auch Scoreboard, Bossbar und Tab-Liste
- Mittig ausgerichtete Elemente bleiben bei jeder Größe genau in der Mitte
- Die Tab-Liste sieht im Editor aus wie im Spiel und bleibt immer im Bild

#### [0.1.43](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.43) · Mods für deine Mitspieler, Spiele überstehen einen Launcher-Neustart

- **Mods für Spieler:** Für deinen Mod-Server erstellt der Launcher eine ZIP mit allen passenden Client-Mods oder direkt ein Profil, das sich selbst aktuell hält
- Laufende Spiele erscheinen nach einem Neustart des Launchers wieder, zum Beispiel nach einem Update
- Behoben: Elytren von Minecraft-Capes sind wieder durchbrochen wie im Original
- Behoben: Reiterleisten waren nach unten gequetscht

#### [0.1.42](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.42) · Seiten für Mod-Ersteller, bessere Server-Konsole, ruhigerer Ping

- Erstellernamen sind anklickbar und zeigen alle Projekte der Person oder des Teams
- Die Server-Konsole nutzt die volle Breite und ist höher
- Installierte Server-Mods und Plugins sind eingeklappt und durchsuchbar
- Minecraft startet mit den Speicher-Einstellungen von Mojang. Das verhindert kurze Hänger, die wie schlechter Ping wirken.

### 8. Dezember 2026

#### [0.1.41](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.41) · Cosmetics aufgeräumt

- Alle „Tragen“-Knöpfe sitzen auf einer Höhe
- Der Reiter „Favoriten“ zeigt keine Zahl mehr

#### [0.1.40](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.40) · Cape-Einstellungen und Elytra in Minecraft-Form

- Neuer Reiter „Im Spiel“: Capes anderer Spieler ausblenden, Stoff-Physik, Wellen, Fahrtwind und Tempo einstellen. Das laufende Spiel übernimmt alles sofort.
- Minecraft-Capes lassen sich mit Stern als Favorit speichern
- Module: „Alle ausschalten“ mit Rückgängig
- Esc-Menü: großer Knopf zum Baggel-Menü
- Baggel-Elytren haben jetzt die Form der Minecraft-Elytra

### 6. Dezember 2026

#### [0.1.39](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.39) · Modrinth-Seiten direkt im Launcher

- Ein Klick auf Mod, Plugin oder Paket öffnet die Projektseite im Launcher: Beschreibung, Bilder, Versionen und Links
- „Cape erstellen“ sitzt neben den Reitern Galerie, Favoriten, Minecraft und Eigene
- Der Favoriten-Stern hat eine neue Form

#### [0.1.38](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.38) · Minecraft-Capes und Hilfe-Seite

- **Minecraft-Capes:** 50 Capes zur Auswahl. Capes, die dir gehören, sehen alle Spieler, die anderen sehen Spieler mit Baggel.
- **Hilfe (F1):** häufige Fragen, Idee oder Fehler melden und der Stand deiner Meldungen
- Lange Listen scrollen flüssiger
- Behoben: Absturz beim Öffnen von HUD-Editor oder Tastenbelegung im Hauptmenü

#### [0.1.37](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.37) · Neuer Cape-Editor

- Die Elytra bekommt auf Wunsch einen eigenen Ausschnitt oder ein eigenes Bild, auch als GIF
- Breite und Höhe getrennt, spiegeln, drehen, Helligkeit, Kontrast und Sättigung
- Animierte Capes in bis zu 2048 × 1024 je Bild
- 3D-Vorschau mit Drehen, Laufen und drei Blickwinkeln

#### [0.1.36](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.36) · Capes bewegen sich wie Stoff

- Das Cape ist eine glatte Fläche ohne Stufen
- Eigene Stoff-Physik: Es hebt sich beim Laufen und federt beim Springen und Fallen
- Schalter „Stoff-Physik“ im Modul Capes

#### [0.1.35](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.35) · Wehende Capes, schärfere GIFs

- Capes wehen sanft, beim Laufen stärker. Abschaltbar im Modul Capes.
- Animierte Capes in doppelter Auflösung

#### [0.1.34](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.34) · Capes reagieren sofort

- „Tragen“ und Favoriten wirken ohne Wartezeit
- Behoben: Meldung „Too many requests“ bei mehreren Klicks
- GIFs laufen als Schleife oder hin und zurück

#### [0.1.33](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.33) · Beliebig viele Capes und Favoriten

- Jeder Account kann beliebig viele Capes gestalten. Trägt ein Cape sieben Tage lang niemand, wird es gelöscht.
- Favoriten mit Stern, dazu die Reiter Galerie, Favoriten und Eigene
- Ein Klick auf den Ersteller zeigt alle seine Capes
- GIFs laufen flüssiger, das Tempo ist im Editor in Prozent einstellbar

#### [0.1.32](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.32) · Große Capes werden automatisch angepasst

- Ist ein Cape zu groß, speichert der Launcher es automatisch in der nächstkleineren Größe und sagt dir, in welcher

#### [0.1.31](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.31) · Capes in viel höherer Auflösung

- Feste Capes: 2048 × 1024 statt 512 × 256
- Animierte Capes: 512 × 256 statt 256 × 128 je Bild

#### [0.1.30](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.30) · Animierte Capes aus GIFs

- GIF oder WebP hochladen und als bewegtes Cape tragen
- Neue Capes erscheinen nach wenigen Sekunden im Spiel
- Baggel-Elytren sind geschlossen und dünner

#### [0.1.29](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.29) · Eigene Capes

- Neuer Reiter „Cosmetics“ mit Galerie: Capes anprobieren, tragen und melden
- Cape-Editor: eigenes Bild über Cape und Elytra legen, mit 3D-Vorschau
- Neue Capes werden geprüft, bevor andere sie sehen
- Im Spiel sehen dich alle Baggel-Spieler mit deinem Cape

#### [0.1.28](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.28) · Spiel-Konsole in eigenem Fenster

- Zeigt live, was Minecraft ausgibt, mit Filter, Suche, Kopieren und Speichern
- Auf Wunsch öffnet sie sich beim Spielstart, sonst jederzeit über „Konsole“

#### [0.1.27](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.27) · NeoForge-Server im Launcher

- Neben Paper, Vanilla und Fabric gibt es jetzt NeoForge
- Passende Mods von Modrinth oder eigene per Drag & Drop

### 5. Dezember 2026

#### [0.1.26](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.26) · Klarere Meldungen beim Verbinden deines Servers

- Kommt keine Verbindung zustande, zeigt der Launcher jetzt den Grund an

#### [0.1.25](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.25) · Eigene Server mit eigener Adresse

- Neuer Reiter „Server“: Server mit Name, Adresse, Art (Paper, Vanilla, Fabric) und Version erstellen
- Starten und stoppen, Live-Konsole, Arbeitsspeicher und Einstellungen wie Beschreibung, Spielmodus und Whitelist
- Passende Plugins und Mods von Modrinth oder eigene .jar-Dateien per Drag & Drop
- Freunde treten über `<name>.play.baggel.de` bei. Du brauchst keine Portfreigabe, und deine eigene IP bleibt verborgen.

#### [0.1.24](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.24) · Shader im Baggel-Menü laden stabil wie in Iris

- Shader-Wechsel im Baggel-Menü läuft jetzt wie in Iris' eigenem Menü: offizielle Iris-Schnittstelle, alte Shader-Optionen werden verworfen
- Im Einzelspieler pausiert die Welt, solange das Pakete-/Shader-Menü offen ist
- Nur ein Wechsel zur Zeit – schnelle Mehrfachklicks lösen keine doppelten Ladevorgänge mehr aus

#### [0.1.23](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.23) · Iris und Sodium passen jetzt immer zusammen

- Passen Mods nicht zusammen, sucht der Launcher eine Kombination, die startet – auch wenn dafür mehrere Mods gleichzeitig älter sein müssen (z. B. Sodium und Sodium Extra für Iris)
- Gibt es für die neueste Iris kein passendes Sodium, wird Iris auf die neueste passende Version gesetzt
- Mods werden nur noch weggelassen, wenn es wirklich keine passende Kombination gibt

#### [0.1.22](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.22) · Spiel-Menü im Launcher-Design, Fehler beim Modul-Schalten behoben

- Fenster im Spiel wie im Launcher: schräge Ecken, leichter Verlauf, helle Oberkante, diagonal gestreifter Schatten
- Mods im Spiel: eine Liste mit farbigen Kategorie-Etiketten, Baggel Client und Fabric API werden nicht mehr gezeigt
- Behoben: Tasten ausgeschalteter Module (z. B. Wegpunkt setzen) lösten nach dem Einschalten nachträglich aus
- Xaero und JourneyMap bekommen ihre Wegpunkt-Tasten zurück, wenn Baggels Wegpunkte aus sind

#### [0.1.21](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.21) · Modpacks und neue Microsoft-Anmeldung

- Modpacks: Fabric-Modpacks von Modrinth suchen und als eigenes Profil installieren, oder eine .mrpack-Datei auf den Launcher ziehen
- Modpack-Updates: der Launcher meldet neue Versionen und aktualisiert mit einem Klick – Welten, Einstellungen und eigene Mods bleiben
- Profile können einen eigenen Fabric Loader nutzen, wenn ein Modpack einen neueren braucht
- Microsoft-Anmeldung im eigenen, privaten Fenster mit Kontoauswahl – kein Ärger mehr mit dem Konto aus Browser oder Store
- Anmeldung mit Code im Browser bleibt als Ausweichweg

#### [0.1.20](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.20) · Animierte Effekte, Streifenschatten abschaltbar

- Polarlicht und Schein sind jetzt animiert – im Launcher und im Spiel
- Gestreifte Schatten lassen sich unter Design abschalten
- Eingefärbte Baggel-Logos in normaler Sättigung, nur das orange Original bleibt kräftiger
- Arbeitsspeicher-Regler im Launcher repariert

#### [0.1.19](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.19) · Großes Logo im Titelbildschirm wieder im Original

- Das Baggel-Logo im Titelbildschirm bleibt immer orange, nur die kleinen Logos folgen der Hauptfarbe

#### [0.1.18](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.18) · Themes und eigenes Design für Launcher und Spiel

- Neue Themes: Standard, Galaxy, Ozean, Wald, Abendrot, Mitternacht und Glas – im Launcher und im Spiel
- Hintergrundfarbe, Rahmenfarbe und Rahmenstärke frei wählbar
- Deckkraft einstellbar: Fenster und Karten können durchsichtig sein
- Hintergrund-Effekte: funkelnde Sterne, Polarlicht oder Schein
- Launcher: Einstellungen → Design, Spiel: Baggel-Menü → Design

#### [0.1.17](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.17) · Neue Mods-Seite, Spielerköpfe, eigene Mods per Drag & Drop

- Mods-Seite im Launcher neu: alle Mods in einer Liste mit Suche und Filter, Profile in einer eigenen Spalte daneben
- Baggel Client und Fabric API werden in der Modliste nicht mehr angezeigt
- Eigene .jar-Dateien einfach auf den Launcher oder ins Spielfenster ziehen; neue Dateien im Mods-Ordner erscheinen sofort
- Neuer Knopf „+ Eigene Mod“ im Mods-Fenster im Spiel
- Spielerköpfe statt Buchstaben bei den Accounts
- Baggel-Logo nicht mehr abgeschnitten, kräftigere Farben und passend zur gewählten Hauptfarbe
- Deutlichere Knöpfe für Updates und Ordner
- Iris und Sodium passen immer zusammen: notfalls wird die neuere Mod auf eine passende ältere Version gesetzt

### 4. Dezember 2026

#### [0.1.16](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.16) · Baggel-Online und Discord Rich Presence immer an

- Baggel-Online und Discord Rich Presence sind jetzt feste Funktionen statt Module
- Discord zeigt nur noch Hauptmenü, Einzelspieler oder Mehrspieler – Weltname und Serveradresse werden nie geteilt

#### [0.1.15](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.15) · Mehr Mods ohne Neustart, kein Einfrieren beim Laden, Discord Rich Presence

- Mods mit neuen Blöcken, Items und Wesen laden im Einzelspieler ohne Neustart (Rezepte, Tags und Kreativ-Inventar inklusive)
- Viele weitere Mods laden jetzt ohne Neustart, z. B. Jade, JEI, Distant Horizons, Waystones, Comforts, Traveler's Backpack, Controlify und Kotlin-Mods
- Das Spiel friert beim Installieren von Mods nicht mehr ein: die Arbeit läuft im Hintergrund, die Mod-Seite zeigt den Fortschritt
- Mods, die Licht oder Grafik komplett ersetzen (z. B. Sodium, ScalableLux), werden sauber als „nach Neustart aktiv“ erkannt
- Absturzschutz verbessert: schaltet alle beteiligten neuen Mods ab, fehlgeschlagenes Laden hinterlässt keine Reste
- Neu: Discord Rich Presence – zeigt Freunden, dass du Baggel spielst (Serveradresse nur auf Wunsch)

#### [0.1.14](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.14) · Mods wie Do a Barrel Roll starten jetzt auch ohne Neustart

- Mods, die eine gemeinsame Startklasse für Spiel und Client nutzen, werden beim Sofort-Laden richtig gestartet (vorher: Fehler „is already registered“)

#### [0.1.13](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.13) · Mods ohne Neustart installieren und an-/ausschalten, übersichtlichere Mod-Seite und Menü

- Die meisten Mods von Modrinth sind direkt nach dem Installieren aktiv – mitten in der Welt, ohne Neustart
- Mods lassen sich im Spiel ohne Neustart aus- und wieder einschalten
- Auch Minimap- und Grafik-Mods (z. B. Xaero's Minimap, Visuality) laufen sofort
- Absturzschutz: Macht eine Mod Fehler, wird nur der fehlerhafte Teil übersprungen
- Mod-Seite neu: klare Zustände (Aktiv, Aktiv nach Neustart, Wartet auf Update), Hinweise nur wenn ein Neustart wirklich nötig ist
- Hauptmenü: Werkzeuge (Mods, Pakete & Shader, Tastenbelegung, Design) als übersichtliche Liste

### 3. Dezember 2026

#### [0.1.12](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.12) · Mods vertragen sich immer, ETF/EMF/ESF dabei, Ressourcenpakete sortieren und löschen

- **Kein Absturz mehr wegen unverträglicher Mods:** Der Launcher prüft vor jedem Start wie Fabric, ob die Mods zusammenpassen, und nimmt sonst automatisch eine passende Version (z. B. Sodium 0.9.2 mit Iris 1.11.7 für 26.3)
- **Neu ab Werk:** Entity Texture Features, Entity Model Features und Entity Sound Features – Ressourcenpakete mit OptiFine-Mobs, -Modellen und -Sounds funktionieren damit
- **Ressourcenpakete sortieren und löschen:** ▲/▼ und Löschen (mit Rückfrage) im Spiel unter Pakete & Shader und im Launcher

#### [0.1.11](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.11) · Ressourcenpakete und Shader von Modrinth – im Spiel und im Launcher

- **Im Spiel:** Baggel-Menü → Pakete & Shader: suchen, installieren und sofort anwenden – Ressourcenpakete laden direkt neu, Shader wechseln live über Iris
- **Ohne Iris:** Iris mit einem Klick installieren, das Spiel startet neu und kehrt zurück
- **Im Launcher:** Mods → Ressourcenpakete / Shader: suchen, installieren, ein- und ausschalten (gilt ab dem nächsten Start)

#### [0.1.10](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.10) · Baggel-Online: Einstellungen pro Account, Baggel-Abzeichen, Wünsche

- **Einstellungen pro Minecraft-Account:** Module, HUD und Tasten werden mit deinem Microsoft-Account gespeichert – auf jedem PC dieselben (Modul „Baggel-Online“).
- **Baggel-Abzeichen:** kleines Baggel-Logo in Tab-Liste und Nametag bei Spielern, die Baggel nutzen – abschaltbar.
- **Idee oder Fehler melden:** im Hauptmenü, in den Modul-Einstellungen und direkt bei einer leeren Modul- oder Mod-Suche.
- **Schnellbeitritt** im Hauptmenü zeigt die Server-Logos.

#### [0.1.9](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.9) · Einstellungen gehen mit zwei Spielen im selben Profil nicht mehr verloren

- Baggel-Profil und Tastenbelegung: ein Spiel ohne eigene Änderung speichert nicht mehr und überschreibt so nichts
- Änderungen mehrerer gleichzeitig laufender Spiele werden zusammengeführt und innerhalb einer Sekunde übernommen
- Chat-Größe im Chat-Modul und im HUD-Editor einstellbar
- Blockmarker ab Werk auf H statt G (G sind Minecrafts Schnellaktionen)
- Launcher: läuft das gewählte Profil schon, startet erst ein zweiter Klick ein weiteres Spiel

#### [0.1.8](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.8) · Start-Menü im Launcher, mehrere Instanzen, einklappbare Tasten, Fadenkreuz mit Kontrastfarbe

- Mehrere Minecraft-Spiele gleichzeitig: Spielen-Knopf mit Menü für Profil und Account, laufende Spiele mit Laufzeit, Log und Beenden
- Tastenbelegung: Mods und Kategorien ein- und ausklappbar, "Alle einklappen"
- Fadenkreuz: hell auf dunklem, dunkel auf hellem Grund

### 2. Dezember 2026

#### [0.1.7](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.7) · Aufgeräumtes Baggel-Menü

- Klarere Seitenleiste, breitere Modul-Karten und übersichtliche Einstellungen
- Ein Klick auf eine Karte öffnet die Einstellungen
- Behoben: Xaero's Minimap änderte Baggels Todespunkt beim Wiedereinstieg
- Behoben: Creative Flight sprang mit Touchpads auf Höchsttempo
- Behoben: Zoom galt fälschlich als doppelt belegt

#### [0.1.6](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.6) · Account im Spiel wechseln

- Account ohne Neustart wechseln, im Hauptmenü oder im Pausenmenü. Danach kehrst du auf den Server oder in die Welt zurück.
- Neuer Bereich „Aktiv“ im Baggel-Menü mit allen eingeschalteten Modulen
- Hinweise zu Einstellungen verdecken keine Regler mehr

#### [0.1.5](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.5) · Ruhigerer Start, bessere Wegpunkte

- Neue Profile starten ohne Sprachausgabe und Musik
- Wegpunkte verschwinden, wenn du direkt davor stehst. Der Abstand ist einstellbar.
- Module schaltest du nur noch über den Schalter, ein Klick auf die Karte öffnet die Einstellungen

### 1. Dezember 2026

#### [0.1.4](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.4) · Creative Flight und Tastenbelegung für alle Mods

- **Creative Flight:** Fluggeschwindigkeit von 11 bis 3000 Blöcken pro Sekunde
- **Tastenbelegung:** alle Tasten von Minecraft, Baggel und jeder Mod an einem Ort, doppelt belegte in Rot
- Koordinaten von Wegpunkten in getrennten Feldern für X, Y und Z

#### [0.1.3](https://github.com/Phantom8174/baggel-releases/releases/tag/v0.1.3) · Erste Version mit automatischen Updates

- Der Launcher sucht beim Start nach neuen Versionen und installiert sie mit einem Klick
- Baggel-Menü mit Bildern auf den Modul-Karten
- Mods im Spiel installieren, viele davon ohne Neustart
- Blockmarker, dazu Wegpunkte im Abgleich mit Xaero's Minimap und JourneyMap

---

Nummern wie 0.1.58 fehlen, wenn ein Bau nicht veröffentlicht wurde.
