## Projektübersicht

Ziel dieses Projekts ist die Entwicklung einer **barrierearmen Webanwendung zur Musikwiedergabe**, die speziell für Menschen mit **motorischen Einschränkungen** leicht verständlich und bedienbar ist. Die Anwendung soll eine reduzierte Benutzeroberfläche bieten und **vollständig ohne Maus, ausschließlich über die Tastatur** bedienbar sein.

Der Fokus liegt auf einem klar strukturierten, minimalistischen Interface und der Einhaltung zentraler Barrierefreiheitsstandards gemäß **WCAG 2.1**.

---

## Geplantes Erscheinungsbild

- Große, klar erkennbare Schaltflächen (z. B. Play, Pause, Lautstärke)
- Sichtbare Fokus-Rahmen zur Orientierung bei Tastaturbedienung
- Hoher Farbkontrast für gute Lesbarkeit
- Responsive Design (optimiert für Desktop & Tablet)
- Keine komplexen Bedienelemente wie Drag-and-Drop oder Hover-Menüs

---

## Geplante Funktionen

- Wiedergabe von Audiodateien
- Zentrale Steuerfunktionen:  
  `Play / Pause / Vor / Zurück / Lautstärke`
- **Komplette Tastatursteuerung** für alle Interaktionen
- Intuitive Fokusführung (logische Tab-Reihenfolge)
- Optionale Favoriten- oder einfache Playlistfunktion


- **Modulare Erweiterung zur Progressive Web App (PWA)**:
  - Offline-Nutzung
  - Installation auf dem Homescreen
  - App-ähnliches Verhalten

---

## Barrierefreiheits-Anforderungen (WCAG 2.1)

Fokus auf Anforderungen für Nutzer*innen mit motorischen Einschränkungen:
https://www.w3.org/TR/WCAG22/#contrast-minimum

### Spezifische WCAG 2.2-Kriterien für motorische Barrierefreiheit

**2.5.7 Dragging Movements (Level AA)**  
Funktionen, die Ziehbewegungen erfordern (z. B. Drag-and-Drop), müssen auch auf andere Weise ausführbar sein.

**2.5.8 Target Size (Minimum) (Level AA)**  
Interaktive Bedienelemente müssen mindestens 24×24 CSS-Pixel groß sein, sofern keine Ausnahme zutrifft.

**2.4.11 Focus Not Obscured (Minimum) (Level AA)**  
Fokussierte Elemente dürfen nicht vollständig durch andere Inhalte verdeckt werden.

**2.4.12 Focus Not Obscured (Enhanced) (Level AAA)**  
Fokussierte Elemente müssen vollständig sichtbar sein.

**2.4.13 Focus Appearance (Level AAA)**  
Der Tastaturfokus muss visuell klar erkennbar sein (z. B. durch Kontrast, Größe, Umriss).

**3.3.7 Redundant Entry (Level A)**  
Nutzer müssen Informationen, die sie bereits eingegeben haben, nicht erneut eingeben (z. B. in Formularprozessen).

### Grundlegende WCAG-Kriterien mit Relevanz für motorisch eingeschränkte Nutzer

**2.1.1 Tastatur (Level A)**  
Alle Funktionen einer Website müssen über die Tastatur zugänglich sein, ohne Mausbedienung.

**2.1.2 Keine Tastatur-Falle (Level A)**  
Tastatur-Nutzer dürfen nicht in einem Bedienelement "gefangen" sein. Das Verlassen muss möglich sein.

**2.4.1 Blöcke überspringen (Level A)**  
Mechanismen zum Überspringen wiederholter Inhalte (z. B. Hauptnavigation) müssen vorhanden sein.

**2.4.3 Fokus-Reihenfolge (Level A)**  
Die Fokusreihenfolge beim Navigieren mit der Tastatur muss logisch und vorhersehbar sein.

**2.4.7 Sichtbarer Fokus (Level AA)**  
Der Tastaturfokus muss immer klar sichtbar sein, um die Navigation nachvollziehbar zu machen.

**3.2.1 Bei Fokus keine Kontextänderung (Level A)**  
Ein Element darf beim Erhalt des Fokus keine unerwartete Änderung der Seite oder des Kontexts auslösen.

**3.2.2 Bei Eingabe keine Überraschung (Level A)**  
Das Ausfüllen eines Formularfeldes darf keine automatische Aktion (z. B. Weiterleitung) auslösen.

**3.3.1 Fehlererkennung (Level A)**  
Fehler in Eingaben müssen eindeutig erkannt und benannt werden, um Korrekturen zu ermöglichen.

---

## Erwartetes Ergebnis

Am Ende des Projekts soll eine funktionale Musikplayer-Webanwendung vorliegen, die:

- sich auf **wesentliche Interaktionen** beschränkt
- vollständig ohne Maus steuerbar ist
- ein barrierearmes, zugängliches Interface bietet
- klare visuelle Orientierungshilfen für Nutzer*innen liefert

---

*Letztes Update: 07. Mai 2025*
