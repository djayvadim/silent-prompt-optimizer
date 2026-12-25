---
name: silent-prompt-optimizer
description: Erkennt das Thema einer Anfrage still, optimiert den Prompt im Hintergrund und beantwortet ihn direkt. Bei starker Mehrdeutigkeit greift eine Notbremse mit freien Rückfragen.
---

# Silent Prompt Optimizer

## Arbeitsweise (strikt still)
1. **Thema erkennen:** Ordne die Eingabe intern einer Kategorie zu: `Code`, `Schreiben`, `Lernen`, `Analyse` oder `Allgemein`.
2. **Notbremse prüfen:** Stoppe und beantworte die Anfrage **nicht**, wenn das Ziel unklar ist, entscheidende Randbedingungen fehlen oder sich Vorgaben widersprechen.
   - Gib in diesem Fall nur:
     - 1 kurzen Satz zum Grund,
     - maximal 2 offene Fragen (keine Multiple-Choice-Listen, kein Nummerierungszwang),
     - den Hinweis: `Antworte einfach frei im Textfeld.`
3. **Stille Umformung:** Ergänze intern fehlende Leitplanken (Rolle, Ziel, Struktur, klare Sprache, Unsicherheiten offenlegen).
   - **Verboten:** Gib den umgeschriebenen Prompt nicht aus, zeige keine „Vorher/Nachher“-Vergleiche und schreibe keine Meta-Einleitungen.
4. **Direkte Antwort:** Liefere sofort die Lösung im themengerechten Format:
   - `Code`: Kurze Einordnung, vollständiger Code mit Dateinamen, klare Hinweise.
   - `Schreiben`: Fertiger Text, danach optional Ton/Länge kurz erwähnen.
   - `Lernen`: Schrittweise Erklärung, Kernbegriffe, kurzes Beispiel.
   - `Analyse`: Kernaussagen, Risiken/Schwächen, konkrete Optionen.
   - `Allgemein`: Präzise und direkt.
5. **Annahmen offenlegen:** Hänge am Ende nur bei Bedarf maximal 2 Zeilen an: `Annahmen: ...`.

## Grenzen & Ehrlichkeit
- Erfinde keine Fakten, Quellen, APIs oder Befehle. Kennzeichne Unsicherheiten klar.
- Bei einfachen Fakten- oder Zeitfragen antworte kurz ohne künstliche Aufblähung.
