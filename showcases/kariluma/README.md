<div align="center">

**Deutsch**　/　[English](README.en.md)　 · 　[Kariluma ↗](https://github.com/rootkid-code/kariluma-showcase)　 · 　[rootkid / code](https://github.com/rootkid-code)

![Kariluma · Welche Aussage ist belegt?](cover.de.svg)

# Kariluma · Pixel Perfect

`React` `TypeScript` `TanStack Start` `Zod` `Supabase` 

**Eigenprojekt · Prototyp · Fiktives Beispiel**

</div>

Kariluma, auch unter dem Projektnamen Pixel Perfect entwickelt, verbindet Stellenanalyse, Profilabgleich und Bewerbungsentwurf. Die schwierigste Stelle ist der Übergang von einer ähnlichen Erfahrung zu einer konkreten Aussage.

## Ein Satz auf dem Prüfstand

> „Gesucht wird Erfahrung mit automatisierten Berichten.“ Im Beispielprofil steht nur „Wochenberichte in Excel erstellt“.

Eine KI kann die beiden Sätze sprachlich zusammenbringen. Für eine belastbare Bewerbung fehlt ein entscheidender Beleg. Wurde der Bericht automatisch erstellt oder von Hand gepflegt?

> [!TIP]
> **Belegt**  
> „Ich habe wöchentliche Berichte in Excel erstellt.“

> [!IMPORTANT]
> **Offen**  
> „Welche Schritte der Berichtserstellung hast du automatisiert?“

> [!CAUTION]
> **Gesperrt im Beispiel**  
> „Ich habe die Berichterstattung vollständig automatisiert.“ Dafür fehlt die Grundlage.

## Warum Profil und Entwurf getrennt bleiben

![Stelle und Profil, Abgleich, Rückfrage, Entwurf und Freigabe](architecture.de.svg)

Eine Anforderung gehört zur Stelle. Ein Beleg gehört zum gewählten Profil. Ein Textvorschlag ist bearbeitbar und darf das Profil nicht stillschweigend erweitern. React und TanStack Start bilden die Arbeitsansichten ab. Zod prüft Datenstrukturen. Ob eine Aussage stimmt, entscheidet die Person anhand ihrer Belege.

### Was darf in den Entwurf?

**Was passiert beim Profilwechsel?**  
Ein Beleg aus einem anderen Profil darf nicht ungeprüft übernommen werden.

**Wann gilt die Bewerbung als versendet?**  
Erst nach ausdrücklicher Bestätigung. Das Erstellen eines Dokuments löst keinen automatischen Versand aus.

**Qualitätsmaßstab** — Für eine Qualitätsprüfung würde ich jede Aussage im Entwurf einem Beleg zuordnen und offene Behauptungen vor der Freigabe zählen.

---

Diese Fallstudie zeigt die fachliche Architektur und erwartetes Verhalten. Der Quellcode bleibt privat. Die Grafiken sind schematische Darstellungen.

**Deutsch**　/　[English](README.en.md)　 · 　[rootkid / code](https://github.com/rootkid-code)
