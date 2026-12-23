# Veto: Lohnt sich ein Qualitätsmodell?

*[English](README.md) · [Español](README.es.md) · Deutsch*

**[Ausprobieren](https://huggingface.co/spaces/JesusRLGonzalez/predictive-quality-mlops)** (Spanisch) | **[Projektseite](https://jesusrlgonzalez.github.io/veto-quality-model/)** (Englisch)

**Die Frage.** Eine Halbleiterlinie hat 590 Sensoren und nur wenige fehlerhafte Lose. Lohnt sich ein Modell, das anzeigt, welche Lose geprüft werden sollten?

**Die Antwort: noch nicht.** Die geschätzte Ersparnis lag bei 7.250 mexikanischen Pesos für 313 Lose. Das Intervall reicht jedoch von 22.000 Verlust bis 20.000 Gewinn. Die Lose sind echt (SECOM, 2008), die Kosten sind meine Annahmen.

**Was mich gestoppt hat.** Bei zufälliger Aufteilung lernt das Modell aus zukünftigen Losen und wirkt besser, als es ist. In zeitlicher Reihenfolge fiel der Wert von 0,154 auf 0,089. Ohne Modell liegt er bei 0,054.

**Nächster Schritt.** Etwa 278 Fehler im Bewertungszeitraum sammeln, rund neun weitere Monate, und dann neu entscheiden.

**Kontakt:** [Produkte und Dienstleistungen](https://jesusrlgonzalez.github.io/landing/productos/) (Spanisch)
