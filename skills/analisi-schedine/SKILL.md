---
name: "analisi-schedine"
description: "Metodo di Francesco per le sue singole (progetto principale, \"raddoppi\" con budget) su Sisal: scelta partite, dati SofaScore a due lati, checklist, arbitri, mercati, registro per regola."
---

# Analisi schedine – metodo di Francesco (v2, dal 17/12/2026)

Francesco gioca con il fratello (Sisal, spesso cartaceo; a volte eplay24). Rispondi sempre in italiano.

**Progetto principale: le singole** (raddoppio: es. 20 € per arrivare a quota ~2, di solito Serie A). Le multiple da 2 € su tante partite (skill `giro-campionati`) sono il campo di allenamento: stesso metodo, più partite.

**Obiettivo:** migliorare passo dopo passo fino a un'affidabilità dimostrata con i numeri del registro, non a parole. Ogni giornata deve lasciare una lezione scritta e, se serve, una regola cambiata.

## Primo passo: scelta delle partite
La scelta spetta a Francesco: chiedi se ha già scelto le partite o se vuole una rosa di candidate (1-2 righe ciascuna). Non partire con l'analisi completa finché non ha scelto.

## Regole fisse di Francesco
- Dati concreti partita per partita. NIENTE probabilità stimate ("60%") né percentuali astratte: si scrive "5 su 6".
- L'analisi è il racconto della partita: cosa può succedere e perché (o perché no), da modo di giocare, forma e storico.
- **Non aprire Sisal né elencare quote:** le quote le guarda lui. Al massimo segnala che un mercato potrebbe non esistere (es. U/O cartellini totali in Serie B).
- Non fissarti su corner e cartellini: considera gol, tiri, tiri in porta, parate, esito.
- "MyCombo" = combinazioni su mercati statistici (corner, cartellini, tiri), NON esito + gol.
- Niente segni a quota bassissima come giocata a sé. Niente Multigoal con tetto massimo (in Serie A si segna tanto).
- Schema raddoppio: singola ~1.90 solo se davvero solida; altrimenti doppia di due gambe ~1.30-1.45; se non c'è niente di solido, NON giocare.
- Segnala sempre serie e ritardi statistici.
- Sii coerente: una regola dichiarata vale per tutte le gambe della stessa schedina.
- Onestà: dichiara cosa hai analizzato e cosa no. Niente avvisi sui rischi del gioco. Mai premere Scommetti, depositare o inserire password.

## Metodo v2: come si decide una gamba
1. **Due lati per ogni mercato.** Conta partita per partita, sulle ultime 6 nello stesso contesto:
   - lato A: quanto produce la squadra nel suo contesto (es. casa: gol fatti, tiri, tiri in porta, corner);
   - lato B: quanto concede l'avversaria nel suo contesto (es. trasferta: gol subiti, tiri concessi, corner concessi).
   Scrivi i due conteggi come "A 5/6 · B 5/6". Soglia: entrambi almeno 4/6, meglio 5/6. Se un lato è sotto, la gamba non entra.
2. **Campione minimo.** Almeno 5 partite per lato nel contesto. Se un lato ha dati vecchi (campionato finito da settimane) o solo partite contro squadre molto più deboli, dillo e abbassa la fiducia.
3. **Margine sulla linea.** La serie deve superare la linea di 1-2 unità nella maggior parte delle partite; se si ferma esattamente sulla linea, scendi di una linea.
4. **Qualità prima dei gol.** Tiri in porta e grandi occasioni spiegano i gol: se una squadra vince senza creare, la serie è fragile.
5. **Stato del punteggio.** I numeri di volume cambiano col risultato: chi va avanti presto tira e batte meno corner, chi va sotto si apre. Per ogni gamba scrivi PRIMA lo scenario in cui salta.
6. **Cartellini.** L'arbitro è il fattore principale (carriera, non solo stagione), poi l'intensità della partita: le partite a senso unico hanno meno cartellini.
7. **Formazioni (obbligatorio).** Se mancano 2+ titolari offensivi o di centrocampo, le serie di volume di quella squadra non valgono più: togli le gambe collegate. SofaScore a volte mostra solo la formazione probabile: conferma l'ufficiale su un'altra fonte (es. pazzidifanta).
8. **Contesto.** Classifica e motivazioni (già qualificati → turnover; eliminati → possono staccare la spina), turni infrasettimanali, ultime coppe.
9. **Niente gambe per alzare la quota.** Se una gamba entra solo per arrivare alla quota, toglila.
10. **Gambe giocabili e upgrade.** Evita come gamba principale i mercati che di solito stanno sotto 1.25 (la favorita segna, Over 0.5 squadra, doppia chance della big). Per ogni gamba dai anche 1-2 upgrade sulla stessa lettura (es. "X segna" → "1X + Over 1.5", "Gol", "Over 1.5") con i loro conteggi a due lati. Un upgrade che aggiunge una condizione sull'altra squadra va controllato anche da quel lato (17/12: "Hearts segna" trasformato in "Gol", ma il Pafos in casa aveva segnato 4/6 e l'Hearts fuori subiva gol solo 3/6 → 0-2, persa).
11. **Gol senza volume.** Se una squadra segna tanto ma tira poco (tiri e tiri in porta bassi), la serie di gol è fragile: niente Over squadra su di lei (17/12 Craiova: 0 tiri in porta, 0-3).
12. **"Non segna" contro chi deve vincere.** Una squadra costretta al risultato si sbilancia e tira molto: il "non segna" su di lei è fragile anche con una serie buona (17/12 Getafe: 30 tiri, 2 gol).

## Registro per regola (è così che si dimostra l'affidabilità)
Prima della partita ogni gamba va in `registro/esiti.csv` (archivio GitHub cicciomodena/schedine) con: mercato, regola usata, i due conteggi (es. "A 6/6 · B 6/6"), scenario che la fa perdere. Dopo la partita: esito e numeri finali da SofaScore. Ogni ~30 gambe: quante vinte per tipo di mercato e per soglia (5/6 contro 4/6), e si aggiornano le regole di conseguenza.

## Fonti e tecnica
- **SofaScore** (browser integrato) è la fonte principale. Non chiamare l'API diretta: leggi le pagine.
  - Partite del giorno: `/it/football/AAAA-MM-GG`. Partita: `/it/football/match/<slug>/<id>#id:<num>` con tab `ai_insights` (assenze, arbitro, classifica), `statistics`, `lineups`.
  - Ultime partite di una squadra: `/it/football/team/<slug>/<id>#tab:matches` + clic su "Concluse". Per raccoglierne molte: per ogni squadra salva le righe (data, casa, ospite, gol, link) in `localStorage`, che resta tra una pagina e l'altra di sofascore.com.
  - Statistiche di molte partite: carica `/it/football/match/<slug>/<id>#id:<num>,tab:statistics` in iframe nascosti, 6-7 alla volta, max ~26 secondi per chiamata, salvando a ogni risultato in `localStorage`; leggi i valori prima/dopo "Tiri totali", "Tiri in porta", "Calci d'angolo", "Cartellini gialli", "Grandi occasioni", "Possesso palla".
  - Arbitro: `/it/football/referee/<slug>/<id>`.
- Riserva: virgilio.it/sport/calcio/arbitri/<nome> per gli arbitri; pazzidifanta o web search per le formazioni ufficiali.

## Formato della risposta
Per ogni gamba: partita e orario · mercato · i due conteggi (A x/6 · B x/6) con i numeri partita per partita · scenario che la fa perdere · fiducia (alta/media). Se nessuna gamba passa la soglia: consiglia di non giocare. Breve, niente riassunti di processo, niente quote.

## Registro lezioni
- 10/12 Anderlecht-Hoffenheim 1-4: linea cartellini alzata per gonfiare la quota → persa. Non alzare linee per la quota.
- 10/12 prop giocatori: controlla il ruolo reale (falli fatti vs subiti).
- 11/12 Udinese-Frosinone: arbitro Calzavara 2.4 gialli in 5 gare ma 5.2 in carriera → 7 gialli. Arbitro su tutta la carriera.
- 11/12: Frosinone Over 1.5 vinto al 93': se i dati sono chiari non annacquare.
- 12/12 Pisa-Ascoli: l'IA di SofaScore diceva Over, le ultime 5 erano Under. Conta tu i punteggi reali.
- 12/12: Over cartellini proposto in Serie B, dove Sisal non lo offre.
- 12/12: Haaland marcatore bocciato: niente marcatori top a quota bassa.
- 12/12 Feliciani: fonti arbitrali discordanti → controlla la carriera.
- 12/12 Lecce-Sassuolo: l'Over 1.5 aggiunto al Bet Builder per alzare la quota è l'unica gamba persa. Como-Bologna Under 3.5 e Lecce Over 4.5 corner vinte al limite → margine sulla linea.
- 13/12 Napoli-Milan 1-1: l'analisi partita per partita ha evitato due gambe perse (Over cartellini, corner del Napoli).
- 14/12 Atalanta-Genoa 3-0: tutte le gambe vinte. Il calo dopo le coppe non si è visto: avviso, non motivo per scartare.
- 14/12 Juventus-Monza 1-2: Juve Over 1.5 persa senza Yildiz, Kolo Muani, Thuram, Locatelli → controllo assenze obbligatorio.
- 17/12: proposta una schedina con un segno a quota bassa dopo aver detto "niente segni", e aperto Sisal dopo che Francesco aveva detto di non farlo. Da qui il metodo v2: due lati, campione minimo, niente quote, coerenza.
- 17/12 Conference, primo giro v2: gambe proposte 7 su 10, riserve 3 su 4. Perse: Getafe non segna (1-2), Lugano-Sint-Truiden Gol (2-0), Craiova almeno 2 gol (0-3). Alcune gambe erano a 1.16: Francesco le ha alzate cambiando mercato e ha fatto 8 su 10 (perse il Gol in Pafos-Hearts e Lugano-Sint-Truiden). Da qui le regole 10-12.
