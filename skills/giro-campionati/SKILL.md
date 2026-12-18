---
name: "giro-campionati"
description: "Metodo di Francesco per il \"giro\": multipla da pochi euro (es. 2 €) su tante partite di più campionati o di una coppa europea, il suo campo di allenamento accanto alle singole."
---

# Giro su più partite (campo di allenamento)

Il progetto principale di Francesco sono le **singole** (skill `analisi-schedine`). Il giro è il campo di allenamento: quando ci sono tante partite mette circa 2 € su una multipla lunga, punta a una vincita grossa sapendo che è difficile, e usa Claude per analizzare **più partite possibile**. Rispondi in italiano.

Usa il **metodo v2** di `analisi-schedine` (due lati, campione minimo, margine sulla linea, scenario che fa perdere, formazioni, niente quote, niente Sisal). Questa skill aggiunge solo cosa cambia per il giro.

## Come si costruisce
- Analizza tutte le partite del turno con i dati a due lati (ultime 6 della squadra di casa in casa, ultime 6 dell'ospite in trasferta), non solo una scrematura.
- Per ogni partita al massimo una gamba: il mercato dove i due lati sono più d'accordo. Se nessun mercato passa la soglia (entrambi almeno 4/6), la partita resta fuori.
- Ordina le gambe per solidità (5/6-6/6 da entrambi i lati prima, 4/6 dopo) e dai una multipla lunga (fino a ~10 gambe, perché è da 2 €) più una versione corta con le 5 più solide.
- Coerenza: se dici "niente segni" per una ragione, quella ragione vale per tutte le gambe.
- Niente quote e niente Sisal: Francesco le guarda lui. Segnala solo i mercati che potrebbero non esistere (es. U/O cartellini totali in Serie B).
- Prima del calcio d'inizio: controllo formazioni (2+ titolari offensivi assenti → via la gamba).

## Campionati
La Serie A la gioca a parte in singola: escludila dal giro. Vanno bene Premier, Liga, Bundesliga, Ligue 1, Serie B, Eredivisie, Belgio, Serie C (dati parziali), coppe europee. Serie D: niente dati sui cartellini. Squadre con il campionato nazionale già finito (es. nordici, Kazakistan, Lettonia a dicembre): i loro dati sono vecchi, dillo.

## Mercati: cosa ha funzionato e cosa no
- **Funziona:** volume della squadra dominante quando anche l'avversaria lo concede (gol squadra, tiri, corner); Gol in partite equilibrate tra squadre che segnano e subiscono (3 su 3 il 13/12).
- **Gol contro una big che tiene la porta:** perso 3 su 3 il 12/12. Serve che la squadra debole crei davvero (tiri in porta nelle ultime 6).
- **Corner "entrambe almeno X" o corner di chi subisce il possesso:** fragile (Gladbach 2 corner col 31% di possesso).
- **Over cartellini:** l'arbitro severo non basta: servono i gialli delle due squadre e una partita tesa.
- **Under corner:** fragile, basta che una squadra vada sotto.
- **Segno secco:** solo se lo squilibrio si vede anche in tiri e tiri in porta; mai per chi non vince da 3+ partite.
- **Assenze pesanti:** con 2+ offensivi chiave fuori (Bayern 13/12, Juve 14/12) le serie di volume non valgono.
- **Coppe all'ultima giornata:** già qualificati → turnover; eliminati → possono staccare la spina.

## Formato
Tabella: partita · gamba · conteggi "A x/6 · B x/6" con i numeri chiave · scenario che la fa perdere. Poi la multipla lunga e quella corta, ordinate per solidità, e le partite escluse con il motivo in una riga.

## Dopo la giornata
Se Francesco manda lo screenshot della schedina, analizza QUELLA. Esiti su SofaScore (`#tab:statistics`). Aggiorna `registro/esiti.csv` (archivio GitHub cicciomodena/schedine) con esito e numeri finali, e conta vinte/perse per mercato e per soglia.

## Registro lezioni
- 12/12 multipla 15 gambe (quota 2795.60, 2.35 €): 7 vinte, 8 perse. Tre Gol su tre persi contro squadre forti che hanno tenuto la porta; Gladbach 2 corner; Over cartellini su solo arbitro.
- 13/12 multipla 13 gambe (quota 109.05, 1.20 €): persa alla prima, Atlético-Valencia 1 (Atlético senza vittorie, 0.56 xG). Perse anche due gambe già segnalate come fragili (Bayern senza 3 titolari, Coventry-Villa Gol).
- 17/12 Conference, primo giro v2 (18 partite analizzate): proposte 7 su 10, riserve 3 su 4. Schedina giocata da Francesco con i mercati alzati: 8 su 10, quota 50.70, persa per due Gol (Lugano-Sint-Truiden 2-0, Pafos-Hearts 0-2). Per ogni gamba servono anche gli upgrade controllati a due lati (regola 10 di `analisi-schedine`).
