<div align="center">

**Deutsch**　/　[English](README.en.md)　 · 　[Kettenwerk ↗](https://github.com/rootkid-code/kettenwerk-showcase)　 · 　[rootkid / code](https://github.com/rootkid-code)

![Kettenwerk · Vom Schleifgeräusch zum Auftrag](cover.de.svg)

# Kettenwerk

`React` `TypeScript` `Supabase` `n8n` `Gemini` 

**Eigenprojekt · Prototyp · Fiktives Beispiel**

</div>

<table><tr><td width="46%"><img src="https://raw.githubusercontent.com/rootkid-code/kettenwerk-showcase/main/workshop.webp" width="100%" alt="Originalmotiv aus Kettenwerk, Gravelbike in der Werkstatt"/></td><td width="54%"><h3>„Mein Rad bremst noch, aber vorne schleift etwas. Geht Freitag?“</h3><p>Am Telefon klingt das nach einem Termin. Für die Werkstatt sind es erst ein Symptom und ein Wunsch. Kettenwerk verbindet Kundenanfragen, Auftragsplanung und Übergabe, damit diese Unterscheidung beim Schichtwechsel erhalten bleibt.</p></td></tr></table>

## Ein Auftrag auf dem Weg durch die Werkstatt

![Anfrage, Annahme, Planung, Abnahme und Übergabe](architecture.de.svg)

Der KI-Assistent Ketty kann den Freitext für die Annahme strukturieren. Die Werkstatt prüft das Rad und ergänzt den Befund. Erst dann lassen sich Aufwand und Teile sinnvoll planen.

- **Annahme** — „Vorne schleift etwas“ übernehmen. Radtyp und Ursache offenlassen.
- **Planung** — Freitag als Wunsch anzeigen. Vor einer Zusage verfügbare Zeit und Teile prüfen.
- **Übergabe** — Befund, vereinbarte Arbeiten und Endabnahme gemeinsam nachvollziehen.

## Ein Auftrag, mehrere Perspektiven

Im Portal interessiert vor allem, ob das Rad fertig ist. Die Werkstatt braucht zusätzlich den Befund, den Teilebedarf und die verfügbare Zeit. Deshalb trenne ich die Ansichten und halte den Auftrag als gemeinsamen Bezugspunkt. React bildet die Oberflächen ab, Supabase hält die Auftragsdaten zusammen. Gemini unterstützt die Aufbereitung von Anfragen. n8n verbindet ausgewählte Prozessschritte.

<details>
<summary><strong>Zwei Sonderfälle aus der Annahme</strong></summary>

**Was passiert, wenn der Terminwunsch fehlt?**  
Die Annahme muss auch ohne Datum möglich bleiben. Ein fehlender Wunsch darf nicht als Zusage erscheinen.

**Was passiert bei zusätzlichem Aufwand?**  
Die Werkstatt hält den Nachtrag getrennt vom ursprünglichen Umfang fest und klärt die Freigabe.

</details>

## Die Pilotfrage

Für einen Pilotversuch würde ich die Zeit von der ersten Nachricht bis zum prüfbaren Auftrag und die Zahl der nötigen Rückfragen messen.

---

Diese Fallstudie zeigt die fachliche Architektur und erwartetes Verhalten. Der Quellcode bleibt privat. Die Grafiken sind schematische Darstellungen.

**Deutsch**　/　[English](README.en.md)　 · 　[rootkid / code](https://github.com/rootkid-code)
