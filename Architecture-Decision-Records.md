## Frontend - Vanilla oder Framework?
**Problemfeld:**  
Benutzerfreundlichkeit, Interaktivität, Wartbarkeit

**Entscheidung:**  
Für die erste Version des Players wird **kein JavaScript-Framework** wie React oder Vue verwendet. Stattdessen wird auf **Vanilla JS mit strukturierter Modularchitektur** gesetzt.

**Begründung:**  
- Reduktion technischer Komplexität zugunsten von Barrierefreiheit  
- Frameworks bringen Overhead mit sich und erfordern zusätzliche Accessibility-Arbeit  
- Fokus liegt auf Einfachheit, Klarheit und Kontrolle über das DOM und die Fokuslogik  
- Leichte Einstiegshürde für spätere Weiterentwicklung oder Drittnutzung

**Alternativen:**  
- React (hohe Verbreitung, große Community)  
- Vue.js (einfacher Einstieg, gute Strukturierungsmöglichkeiten)  
- Svelte (leichgewichtig, modern, wenig Overhead)

**Konsequenzen:**  
- Höherer initialer Umsetzungsaufwand für UI-Logik  
- Weniger abstrahiertes State-Management  
- Maximale Kontrolle über Accessibility und HTML-Semantik


## Musik abspielen
Abstraktionsschicht oder <audio>-Element?
Verwaltung Status? (play, paused, error)


## Bedienlogik für Tastatursteuerung
Wird ein zentrales Key-Handling-Modul verwendet? Oder verteilt auf Komponenten?

## Datenhaltung im Browser
Nutzung LocalStorage, IndexedDB...

