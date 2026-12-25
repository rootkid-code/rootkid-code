<div align="center">

**Deutsch**　/　[English](README.en.md)　 · 　[RepoPilot ↗](https://github.com/rootkid-code/repopilot-showcase)　 · 　[rootkid / code](https://github.com/rootkid-code)

![RepoPilot · Was passiert beim nächsten Klick?](cover.de.svg)

# RepoPilot

`Electron` `React` `Git` `GitHub` `Docker` 

**Eigenprojekt · Prototyp · Fiktives Beispiel**

</div>

> „Mein Projekt hat lokale Änderungen. Auf GitHub ist inzwischen auch etwas passiert. Kann ich jetzt synchronisieren?“

RepoPilot bündelt lokale Projekte, GitHub und Prüfungen in einer Windows-Anwendung. Gerade wenn sich beide Seiten geändert haben, möchte ich vor dem nächsten Klick verstehen, was er bewirkt.

## Zwei Ansichten für dieselbe Entscheidung

| Einsteiger | Profi |
| --- | --- |
| Was muss ich beachten? | Welche Änderungen sind lokal und welche auf GitHub? |
| Ein verständlicher nächster Schritt | Befehl und Auswirkungen im Detail |

Im Schutzmodus bleibt RepoPilot lesend. Die einfache Ansicht beschreibt die Situation in einem Satz. Die Profi-Ansicht zeigt mehr Details zur gleichen Entscheidung. So kann man mit der Aufgabe beginnen und bei Bedarf zum konkreten Befehl wechseln.

## Warum die Oberfläche keinen Befehl direkt ausführt

![Oberfläche, lokaler Kern, Freigabe, Ausführung und Journal](architecture.de.svg)

Die React-Oberfläche in Electron stellt eine Aktion zur Auswahl. Der lokale Kern ordnet sie ein und steuert den Auftrag. Git, GitHub und Docker haben jeweils eigene Anbindungen. So kann dieselbe Prüfung für beide Bedienmodi gelten. Ein lokaler Testlauf und eine Änderung auf GitHub bleiben getrennte Aktionen.

### Vor und nach der Freigabe

1. **Überblick** — Lokale Änderungen und neue Commits auf GitHub getrennt anzeigen.
2. **Entscheidung** — Vor einem Schreibvorgang die betroffenen Änderungen prüfen. Bei unklarer Lage abbrechen.
3. **Kontrolle** — Nach einem freigegebenen Schritt den Projektzustand erneut lesen und das Ergebnis im Journal prüfen.

> [!NOTE]
> Die Titelgrafik illustriert den Schutzmodus im aktuellen Graphit-Design. Sie ist kein Live-Status.

## Was bei einem Abbruch zählt

**Was passiert beim Abbrechen?**  
Ohne Freigabe darf der ausgewählte Schreibvorgang nicht starten.

**Was passiert bei einem fehlgeschlagenen Test?**  
Der Fehler muss dem richtigen Projekt und Lauf zugeordnet bleiben. Eine erfolgreiche Synchronisation sagt nichts über den Test aus.

In einem Nutzungstest würde ich vor dem Klick fragen, welche Dateien oder entfernten Daten sich gleich ändern. Die Antwort zeigt, ob die Oberfläche die Wirkung verständlich erklärt.

---

Diese Fallstudie zeigt die fachliche Architektur und erwartetes Verhalten. Der Quellcode bleibt privat. Die Grafiken sind schematische Darstellungen.

**Deutsch**　/　[English](README.en.md)　 · 　[rootkid / code](https://github.com/rootkid-code)
