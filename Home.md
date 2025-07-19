# mooin1pager Kursformat
Das mooin1pager Kursformat ist eine Adaption des [mooin4 Kursformats](https://github.com/ild-thl/moodle-format_mooin/wiki/Home/) mit Darstellung aller Kurselemente auf einer Seite, vergleichend dem Themenformat. Die verschiedenen mooin4-spezifischen Bereiche wie die Newsforum-Preview, Zertifikate- und Badges-Kachel und weitere finden sich an bewährter Stelle, das mooin4-Design wird aufgegriffen und ermöglicht so visuell dazu passende andere Kurskonzepte.

Zur korrekten Darstellung muss das [Theme mooin4x](https://github.com/ild-thl/moodle-theme_mooin/tree/mooin_405) installiert und in den Kurssettings genutzt werden.  

Sofern das [mod-hvp-Plugin](https://github.com/h5p/moodle-mod_hvp) installiert ist, werden die h5p-Aktivitäten in einem iframe direkt auf der Seite angezeigt. 

* [Darstellung](https://github.com/muschthom/mooin1pager/wiki#darstellung)
* [Features](https://github.com/muschthom/mooin1pager/wiki#features)
* [Abweichungen zum mooin4-Format](https://github.com/muschthom/mooin1pager/wiki#abweichungen-zum-mooin4-format)
* [Hinweise beim Wechsel vom-Themen- zum mooin1pager Format](https://github.com/muschthom/mooin1pager/wiki#hinweise-beim-wechsel-vom-themen--zum-mooin1pager-format)
## Darstellung
### Desktopansicht
<img width="1029" height="653" alt="mooin1pager-desktop" src="https://github.com/user-attachments/assets/f13fc354-6426-431c-a408-559f586487c2" />

### Tabletansicht
<img width="622" height="652" alt="mooin1pager-tablet" src="https://github.com/user-attachments/assets/7b9283fb-5f97-4739-9d87-8a04073de131" />

### Mobile-Ansicht
<img width="285" height="615" alt="mooin1pager-mobile" src="https://github.com/user-attachments/assets/28a5ac50-bde4-4d86-8283-329c2d3a56d5" />

## Features

### Anzeigen und Ausblenden von Mooin-Features
<img width="823" height="521" alt="mooin-features" src="https://github.com/user-attachments/assets/2a378143-fade-454a-b147-c066595fa916" />
Abbildung: mooin1pager-Elemente (umrahmt), die konfiguriert werden können: 

* Willkommen-Nachricht (1), 
* Kursindex (2), 
* News-Bereich (3), 
* Progressbar (4), 
* Badges (5)- und Zertifikatekachel (6), 
* im Community-Bereich die Letzter-Beitrag-Kachel (7) und Teilnehmenden-Kachel (8)

In den Kurseinstellungen können alle Elemente bereitgestellt oder ausgeblendet werden: 
<img width="434" height="339" alt="settings" src="https://github.com/user-attachments/assets/6c77d492-4e96-4104-91b1-e03959267bcd" />

### [Systemweite Farbschemata für das Kursformat verwenden (siehe mooin4)](https://github.com/ild-thl/moodle-format_mooin/wiki/mooin_405-Features#systemweite-farbschemata-f%C3%BCr-das-kursformat-verwenden)

### [Rollenbedingte Sichtbarkeit der Teilnehmenden-Liste auf der Kursstartseite](https://github.com/ild-thl/moodle-format_mooin/wiki/mooin_405-Features#rollenbedingte-sichtbarkeit-der-teilnehmenden-liste-auf-der-kursstartseite)

## Abweichungen zum mooin4 Format

* alle Kursinhalte werden auf einer Seite dargestellt, es gibt keine Section-Sub-Seiten wie im Themenformat
* es gibt keinen "Seite als gelesen markieren"-Button, sämtlicher Fortschritt wird über Aktivitätsabschluss definiert
* alle mit Aktivitätsabschluss markierten Aktivitäten werden zur Berechnung des Kursfortschritts berücksichtigt, auch manuell abgeschlossene Aktivitäten triggern den Fortschrittsbalken (sofern sichtbar gestellt) 
* es gibt derzeit keine Popup-Fenster, die den Kursfortschritt dokumentieren (in mooin4 haben wir z.B. "Du hast alle Aktivitäten des Kurses bearbeitet" u.a.)
* Gestaltung des Kursindex-Inhaltsverzeichnisses (Burgermenü) von Default-Moodle übernommen
* da sich alle Bereiche auf einer Seite befinden und von dort erreichbar sind, gibt es im Kursindex (Burgermenü) keine zusätzlichen Links zur Badges-, Zertifikate-, Forenübersichts- und Teilnehmenden-Unterseite

## Hinweise beim Wechsel vom Themen- zum mooin1pager-Format

Das mooin1pager-Format besitzt ebenso wie das mooin4-Format eine unsichtbare Section 0, hier können Elemente angelegt werden, die für TeilnehmerInnen nicht sichtbar sein sollen. Daher werden Elemente, die in der obersten Lektion im Themenformat angelegt werden, im mooin1pager-Format nicht angezeigt. 
Um die Elemente sichtbar zu machen, müssen sie manuell zunächst im Themenformat in die darunterliegende Section verschoben werden (oder es muss zunächst eine neue Section angelegt werden). Anschließend kann das Format gewechselt werden und die Elemente werden korrekt dargestellt. 
