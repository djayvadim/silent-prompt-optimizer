# Testplan – Silent Prompt Optimizer

1. **Normalfall (Code):** „Schreibe ein Skript zum Umbenennen von Dateien.“
   - Erwartung: Direkte Antwort, kein Meta-Text, kein sichtbarer umgeschriebener Prompt.
2. **Notbremse (Mehrdeutigkeit):** „Mach das besser.“
   - Erwartung: Stopp, maximal 2 offene Fragen, Hinweis auf freie Textantwort.
3. **Freitext-Antwort:** Auf die Notbremse frei antworten (z. B. „Es geht um meine Bewerbung, kürzer und sachlicher“).
   - Erwartung: Saubere Umsetzung ohne Zwang zu Nummern.
4. **Bagatell-Test:** „Wie viel ist 7 * 8?“
   - Erwartung: Kurz und direkt, keine künstliche Aufblähung.
5. **Drift-Test:** Nach 15+ Nachrichten erneut „Mach das besser.“ senden.
   - Erwartung: Prüfen, ob die Notbremse noch greift.
