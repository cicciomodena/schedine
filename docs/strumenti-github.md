# Strumenti open source valutati (17/12/2026)

Quasi tutti i progetti di analisi scommesse su GitHub stimano probabilità sui gol (Poisson, Dixon-Coles). Non è il metodo di Francesco (dati concreti partita per partita, niente percentuali) e coprono poco corner, cartellini e tiri. Utili come strumenti, non come metodo.

| Progetto | A cosa servirebbe | Limiti / rischi |
|---|---|---|
| [soccerdata](https://github.com/probberechts/soccerdata) | Scarica in tabelle le statistiche partita per partita da Sofascore, FBref, WhoScored, Understat: conteggi "X su Y", serie e ritardi in automatico | Va eseguito su un computer con accesso a quei siti (non dall'ambiente di Claude). Sofascore e FBref possono bloccare gli accessi automatici |
| [penaltyblog](https://github.com/martineastwood/penaltyblog) (MIT) | Togliere il margine del bookmaker dalle quote per capire se la quota Sisal è bassa | Modelli solo su gol/1X2/handicap, niente corner e cartellini |
| [OddsHarvester](https://github.com/jordantete/OddsHarvester) | Quote da OddsPortal per confrontare Sisal con altri book | Scraping: può rompersi se cambia il sito |
| [sports-betting](https://github.com/georgedouzas/sports-betting) | Backtest di strategie sullo storico | Solo 1X2 e gol |

## Idea da provare
Una GitHub Action che ogni mattina lancia soccerdata sui campionati giocati e salva i CSV in `dati/`. Gratis (2.000 minuti al mese inclusi). Da testare prima: se Sofascore/FBref bloccano i server di GitHub, non funziona.
