# WickBox 15m + 1m Entry – TradingView (Pine Script v6)

Eigener TradingView-Indikator und die passende Strategie für den Strategietester.
Docht-Boxen aus dem höheren Zeitrahmen (15 Min / 1 Std / 4 Std), Signal, wenn der Kurs in eine Box hineinläuft
und sie wieder verlässt – Stop-Loss an der Box, Ziel nach Chance/Risiko (CRV).

- `WickBox_Indikator.pine` – Indikator zum Handeln (Boxen, Pfeile, Alarme, Statistik)
- `WickBox_Strategie.pine` – gleiche Logik als Strategie für den Strategietester

## Verlauf
Jeder Commit ist eine in TradingView gespeicherte Version (Datum = Speicherzeit in TradingView, UTC).
Gleiche Inhalte sind nur einmal enthalten. Indikator: 57 verschiedene von 59 gespeicherten Versionen,
Strategie: 129 verschiedene von 202 (viele Speicherungen entstanden durch die automatischen Backtests).

Inhaltliche Versionen (Kurzfassung):
- **v9** – Mindest-Stop-Filter, Option „Streng: nur von derselben Seite“ (nur in der Strategie)
- **v7** – Filter Trend / ADX / Volumen, Box-Sperre bis Trade-Ende
- **v5** – neue Standardwerte (CRV 2, Box ≥ 1,5 ATR)
- **v2** – Statistik-Tabelle, Long/Short-Boxen
- **v1** – erste Version

Backtest-Ergebnisse: https://vrilyassluxion.github.io/tools/wickbox/
