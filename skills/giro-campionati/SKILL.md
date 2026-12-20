---
name: "giro-campionati"
description: "Metodo di Francesco per il \"giro\": multipla da pochi euro (es. 2 €) su tante partite di più campionati o di una coppa europea, il suo campo di allenamento accanto alle singole."
---

# Giro su più partite (campo di allenamento)

Il progetto principale di Francesco sono le **singole** (skill `analisi-schedine`). Il giro è il campo di allenamento: quando ci sono tante partite mette circa 2 € su una multipla lunga, punta a una vincita grossa sapendo che è difficile, e usa Claude per analizzare **più partite possibile**. Rispondi in italiano.

Usa il **metodo v2** di `analisi-schedine` (due lati, campione minimo, margine sulla linea, scenario che fa perdere, formazioni, upgrade controllati, niente quote, niente Sisal) e la sua **checklist completa obbligatoria** su OGNI partita: numeri a due lati, modo di giocare di entrambe, come arrivano (forma in tutte le competizioni, riposo, coppe), assenze, arbitro su carriera, precedenti, motivazioni, serie. Tante partite non sono una scusa per un'analisi più leggera: non c'è fretta, Francesco vuole un lavoro completo anche se ci vogliono 30 minuti. Questa skill aggiunge solo cosa cambia per il giro.

Se Francesco chiede una multipla di sola Serie A, si fa con questo metodo (l'esclusione della Serie A vale solo per il giro misto).

## Come si costruisce
- Analizza tutte le partite del turno con i dati a due lati (ultime 6 della squadra di casa in casa, ultime 6 dell'ospite in trasferta), non solo una scrematura.
- Per ogni partita al massimo una gamba: il mercato dove i due lati sono più d'accordo. Se nessun mercato passa la soglia (entrambi almeno 4/6), la partita resta fuori.
- Niente gambe che di solito stanno sotto 1.30 (la favorita segna, Over 0.5, Over 1.5 in partite da ~3 gol, linee di tiri in porta sotto la media della squadra): Francesco non le gioca. Cerca la linea sopra o un mercato vicino (Multigol casa 1-3, combo, corner 1X2) e controllalo a due lati; se non regge, la partita resta fuori (regola 14 di `analisi-schedine`). Per ogni gamba dai anche 1-2 upgrade sulla stessa lettura, ciascuno con i suoi conteggi a due lati, così sa quali reggono e quali no.
- Ordina le gambe per solidità (5/6-6/6 da entrambi i lati prima, 4/6 dopo) e dai una multipla lunga (fino a ~10 gambe, perché è da 2 €) più una versione corta con le 5 più solide. Le gambe sotto soglia non entrano: toglile tu.
- MyCombo = mercati statistici (corner, cartellini, tiri), massimo 2 condizioni.
- Coerenza: se dici "niente segni" per una ragione, quella ragione vale per tutte le gambe.
- Niente quote e niente Sisal: Francesco le guarda lui. Segnala solo i mercati che potrebbero non esistere (es. U/O cartellini totali in Serie B; in Conference i tiri solo in My Combo).
- Se Francesco cambia un mercato, verifica subito che i dati lo sostengano da tutti e due i lati.
- Prima del calcio d'inizio: controllo formazioni (2+ titolari offensivi assenti → via la gamba).

## Campionati
La Serie A la gioca a parte in singola: escludila dal giro. Vanno bene Premier, Liga, Bundesliga, Ligue 1, Serie B, Eredivisie, Belgio, Serie C (dati parziali), coppe europee. Serie D: niente dati sui cartellini. Squadre con il campionato nazionale già finito (es. nordici, Kazakistan, Lettonia a dicembre): i loro dati sono vecchi, dillo.

## Mercati: cosa ha funzionato e cosa no
- **Funziona:** volume della squadra dominante quando anche l'avversaria lo concede (gol squadra, tiri, tiri in porta, corner); Gol in partite equilibrate tra squadre che segnano e subiscono (3 su 3 il 13/12).
- **Gol:** la squadra più debole deve creare davvero (tiri in porta nelle ultime 6) e l'altra deve concedere. Perso 3 su 3 il 12/12 contro big che tenevano la porta; perso 2 su 3 il 17/12; perso di nuovo il 19/12 (Barcellona-Real Sociedad 3-0, Gol + Over). Contro una big in casa il Gol non si propone, anche con 5/6 · 5/5.
- **Multigol casa 1-3:** funziona contro squadre di metà o bassa classifica (3 su 3 il 19/12: Carrarese, Padova, Mainz). Contro una delle prime 3 in forma la squadra di casa può restare a zero (Ascoli-Modena 0-2, Utrecht-Heerenveen 0-0 il 19/12).
- **Gol tra squadre che segnano e subiscono:** ha retto anche il 19/12 (Fortuna-Sparta 1-2: Sparta fuori 6/6 Gol, precedenti 2-2).
- **Corner 1X2 della squadra dominante:** buona alternativa a quota giocabile (Siviglia-Racing 6-2 il 19/12).
- **Gol squadra senza volume:** chi segna tanto ma tira poco è fragile (Craiova 17/12: 0 tiri in porta, 0-3).
- **"Non segna" contro chi deve vincere:** fragile, quella squadra si sbilancia (Getafe 17/12: 30 tiri, 2 gol).
- **Corner "entrambe almeno X" o corner di chi subisce il possesso:** fragile (Gladbach 2 corner col 31% di possesso). Meglio il totale o i corner della squadra dominante.
- **Over cartellini:** l'arbitro severo non basta: servono i gialli delle due squadre e una partita tesa.
- **Under corner:** fragile, basta che una squadra vada sotto.
- **Segno secco:** solo se lo squilibrio si vede anche in tiri e tiri in porta; mai per chi non vince da 3+ partite (Atlético 13/12).
- **Assenze pesanti:** con 2+ offensivi chiave fuori (Bayern 13/12, Juve 14/12) le serie di volume non valgono.
- **Coppe all'ultima giornata:** già qualificati → turnover; eliminati → possono staccare la spina.

## Formato
Tabella: partita · gamba · conteggi "A x/6 · B x/6" con i numeri chiave · upgrade (con conteggi) · scenario che la fa perdere. Poi la multipla lunga e quella corta, ordinate per solidità, e le partite escluse con il motivo in una riga.

## Dopo la giornata
Se Francesco manda lo screenshot della schedina, analizza QUELLA (le gambe giocate davvero). Esiti su SofaScore (`#tab:statistics`: risultato, corner, gialli; tab 1º/2º per i tempi). Aggiorna `registro/esiti.csv` (archivio GitHub cicciomodena/schedine) con esito e numeri finali, e conta vinte/perse per mercato e per soglia.

## Registro lezioni
- 12/12 multipla 15 gambe (quota 2795.60, 2.35 €): 7 vinte, 8 perse. Perse: Gol in Fulham-Brentford, Ipswich-Newcastle, PSG-Paris FC; Liverpool-Leeds Over 3.5 punti cartellini; Cesena-Palermo Over 2.5; Gladbach-Francoforte "entrambe almeno 3 corner"; Nizza-Lens 1X+Over 1.5; Brest 1.
- 13/12 multipla 13 gambe (quota 109.05, 1.20 €): persa alla prima, Atlético-Valencia 1 (Atlético senza vittorie, 0.56 xG). Perse anche due gambe già segnalate come fragili (Hoffenheim-Bayern corner 2 col Bayern senza 3 titolari, Coventry-Villa Gol).
- 17/12 Conference, primo giro v2 (18 partite analizzate): proposte 7 su 10, riserve 3 su 4. Schedina giocata da Francesco con i mercati alzati: 8 su 10, quota 50.70, persa per due Gol (Lugano-Sint-Truiden 2-0, Pafos-Hearts 0-2).
- 19/12 multipla 12 gambe (quota 105.33, 8.60 €): persa. Prima proposta con gambe a 1.13-1.23, rifatta su linee giocabili dopo la correzione di Francesco. Vinte: Carrarese, Padova e Mainz Multigol casa 1-3, Valencia-Espanyol Over 4.5 cartellini (7 gialli), Fortuna-Sparta Gol, più due scelte di Francesco (Sorrento-Potenza X2 + Over 1.5, Parma Over 1.5 cartellini). Perse: Benevento-Pisa Over 8.5 corner (8 corner), Ascoli e Utrecht Multigol casa 1-3 (0 gol contro 2ª e 3ª), Barcellona-Real Sociedad Gol + Over (3-0), Elversberg-HSV Over 2.5 proposto (1-1 con xG 2.68-0.53). Proposte non giocate: Siviglia corner 1X2 e Leverkusen-Francoforte Over 2.5, entrambe vinte. SofaScore ha bloccato il browser per troppe pagine: vedi "Velocità" in `analisi-schedine`.