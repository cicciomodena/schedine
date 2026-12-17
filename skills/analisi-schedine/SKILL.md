---
name: "analisi-schedine"
description: "Metodo di Francesco per i suoi \"raddoppi pesanti\" (giocate con tanto budget) su Sisal: scelta partite, fonti SofaScore, checklist dati, arbitri, mercati, lezioni dagli errori."
---

# Analisi schedine – metodo di Francesco

Francesco gioca con il fratello (Sisal, spesso cartaceo; a volte eplay24). Tracking sulla dashboard modenaroadto.netlify.app. Rispondi sempre in italiano.

**Quando si usa:** solo per i "raddoppi pesanti", cioè le giocate con tanto budget (es. 20€ per arrivare a quota ~2). Per schedine leggere o multiple da pochi euro non serve.

## Primo passo: scelta delle partite
La scelta delle partite spetta a Francesco. All'inizio chiedigli sempre:
- se ha già scelto le partite (allora analizza solo quelle), oppure
- se vuole che tu gli proponga una rosa di candidate (fascia oraria/campionati che indica lui), con 1-2 righe di motivazione ciascuna. Poi decide lui quali analizzare a fondo.
Non partire con l'analisi completa finché non ha scelto.

## Come vuole l'analisi (regole fisse)
- Ragiona come uno scommettitore professionista: dati concreti partita per partita, NON probabilità stimate ("60%") e niente percentuali astratte.
- Valuta tutto a ritroso: stile di gioco (possesso, tiri, grandi occasioni, corner, falli), casa/trasferta, rendimento contro avversari di stile simile, storico/precedenti, assenze, contesto (classifica, stanchezza, turni infrasettimanali).
- Non fissarti solo su corner e cartellini: considera anche gol, marcatori, parate, esito.
- "MyCombo" = combinazioni su mercati statistici (corner, cartellini, tiri, ecc.), NON esito + gol.
- Focus su singole e doppie. Niente quote bassissime (tipo 1.26 su un "1 fisso") come giocata a sé.
- Schema "raddoppio": una singola ≥1.90 solo se davvero solida; altrimenti doppia di due gambe ~1.30–1.45 per arrivare a ~2.0; se non c'è niente di solido, consiglia di NON giocare.
- Se manca un accesso o un dato, chiediglielo. Sii onesto su cosa hai analizzato e cosa no: non dichiarare un'analisi che non hai fatto.
- Non ripetere avvisi sui rischi del gioco: li conosce.
- Mai premere Scommetti, depositare o inserire password.

## Fonti e come usarle
1. **SofaScore (Premium, browser integrato dell'app desktop)** – NON chiamare l'API diretta (bloccata); leggi le pagine.
   - Elenco partite: `/it/football/AAAA-MM-GG` → link `/it/football/match/<slug>/<id>#id:<num>`.
   - Tab `#tab:ai_insights` (scorri fino in fondo per caricare tutto): pronostico IA, assenze, precedenti, "Forma attuale" con le ultime 10, "Statistiche della stagione" (gol, tiri, tiri in porta, corner, falli, ammonizioni, possesso; prima colonna = squadra di casa) e **Arbitro** con medie stagione corrente + precedente + storico con le due squadre.
   - Tab `#tab:additional_odds`: quote 1X2, U/O gol, Gol/NoGol, U/O corner, Total Cards (clicca il nome del mercato e leggi la prima riga).
   - `#tab:lineups` per le formazioni ufficiali (~1h prima).
   - SofaScore è la fonte principale per tutto: arbitro designato e sue statistiche, orari, statistiche di squadra e giocatori (molte più stat delle altre fonti). Usa le fonti esterne solo se un dato manca su SofaScore.
2. **Sisal** (`/scommesse-matchpoint/evento/calcio/<campionato>/<casa>-<ospite>`): verifica SEMPRE che il mercato esista e la quota reale. Apri poche pagine e lentamente (blocco 403 dopo navigazioni rapide). Tab: PRINCIPALI, CORNER, SANZIONI, My Combo.
   - In Serie B **non esiste U/O cartellini totali** (solo "giocatore ammonito Sì/No"). Corner Serie B: 1X2 corner, fasce totali (6-8, 9-11…), "almeno X corner in entrambi i tempi", "squadra X almeno Y corner".
   - Mercati cartellini Sisal spesso a punti (giallo 1, rosso 2).
3. **Solo come riserva** (se SofaScore non ha il dato): designazioni su tuttomercatoweb.com; storico arbitri su virgilio.it/sport/calcio/arbitri/<nome> o tabelle arbitri di fussballtransfers/footmercato.
5. **TotalCorner** (pagine squadra): corner partita per partita.
6. **CentroQuote/OddsPortal**: confronto quote 1X2/O-U/BTTS.
7. Web search per probabili formazioni, infortuni, conferenze.

## Checklist per ogni partita
1. Orario ufficiale e arbitro designato.
2. Forma ultime 10 di entrambe con i punteggi; conta tu gli esiti rilevanti (Over/Under, Gol, corner) invece di fidarti delle frasi riassuntive.
3. Medie stagione casa/trasferta: gol fatti/subiti, tiri, tiri in porta, corner, falli, gialli, possesso → deduci lo stile (chi fa possesso, chi tira, chi si chiude).
4. Arbitro: media stagione corrente E precedente (campione ≥15 partite) e storico con le due squadre.
5. Assenze e formazioni ufficiali; motivazioni e classifica; turni infrasettimanali.
6. Precedenti (ultimi 5-10).
7. Confronta con la quota Sisal: gioca solo se i dati sostengono il mercato più della quota.

## Formato della risposta
Per ogni pick: partita e orario · mercato · quota Sisal letta · quota minima sotto cui non giocare · 3-4 dati partita per partita che la giustificano · cosa la fa perdere. Schedina in chat (gioca cartaceo). Breve, niente riassunti di processo.

## Registro lezioni (aggiornare dopo ogni giornata)
- 11/12/2026 Udinese-Frosinone (2-3): arbitro Calzavara, 2.4 gialli in 5 gare di A ma 5.2 in carriera → 7 gialli. Lezione: valuta l'arbitro su tutta la carriera recente, non su un campione piccolo.
- 11/12/2026: Frosinone Over 1.5 vinto al 93'; ero stato troppo prudente nonostante i dati in trasferta. Se i dati partita per partita sono chiari, non annacquare.
- 10/12/2026 Anderlecht-Hoffenheim 1-4: persa andando contro il mercato e alzando la linea cartellini solo per avere una quota migliore. Non alzare linee per gonfiare la quota.
- 10/12/2026 prop giocatori persa: Kabak non ammonito, Iglesias rigore sbagliato, Scamacca subisce falli invece di farli. Per le prop controlla il ruolo reale del giocatore (falli fatti vs subiti).
- 12/12/2026 Pisa-Ascoli: l'IA SofaScore diceva Over ma le ultime 5 del Pisa erano tutte Under. Verifica sempre i punteggi reali, l'IA può sbagliare.
- 12/12/2026: proposto Over cartellini in Serie B che Sisal non offre. Controlla che il mercato esista su Sisal prima di proporlo.
- 12/12/2026: Haaland marcatore bocciato da Francesco: non proporre marcatori top a quota bassa come singola "di valore".
- 12/12/2026 (partite delle 15): proposte candidate a 1.22-1.30 (Over 1.5, Under 3.5, corner bassi) → bocciate. Già nella rosa iniziale leggi le quote Sisal e proponi solo mercati da 1.35-1.50 per gamba (o singola ~1.90), cercando anche su corner, cartellini e falli, non solo gol.
- 12/12/2026 Feliciani: SofaScore dava 2.0 gialli (4 gare), Virgilio 3.8 nella stessa stagione e 3.17 di carriera in A. Se le fonti sull'arbitro non coincidono, controlla sempre la carriera prima di giocare l'Under cartellini.