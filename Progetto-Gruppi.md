# Progetto Gruppi (issue #3)

> **Stato al 14 ottobre 2026**: fasi F1–F5 fatte e provate, F6 in parte (archivio sì, riattivazione e pulizia automatica rimandate), più la **modalità partecipante** (#23). Dettagli in fondo.

Liste condivise non solo in famiglia: una festa, una cena, una gita. Decisioni prese il 9 ottobre 2026.

## Decisioni

| # | Domanda | Decisione |
|---|---|---|
| D1 | Che tipi di gruppo? | **Famiglia** (una per persona, condivide tutto) e **gruppi evento** (quanti vuoi, condividono solo liste, spese e conti). Un "evento senza data" vale come gruppo stabile (es. coinquilini). |
| D2 | Un ospite anonimo può creare gruppi? | **No**: entra in quelli a cui è invitato. Per creare serve email o Google. |
| D3 | Chi entra in famiglia va approvato? | **Sì**: "Moira vuole entrare · Accetta / Rifiuta". Nei gruppi evento si entra subito col link. |
| D4 | Come si dividono i conti? | **Parti uguali**, con la possibilità di escludere qualcuno (es. bambini). Niente divisione per prodotto per ora. |

## Regola d'oro

L'amico della festa **non vede mai** il salvadanaio, lo storico, le ricette né le spese di famiglia. La separazione sta nelle regole del database, non solo nell'app.

| | Famiglia | Gruppo evento |
|---|---|---|
| Quanti | 1 per persona | quanti vuoi |
| Condivide | liste, spese in corso, salvadanaio, storico, ricette, reparti | solo le sue liste, le sue spese, i conti |
| Durata | per sempre | archiviato dopo l'evento, cancellato dopo 60 giorni |
| Invito | link 48 h, un uso, **con approvazione** | link fino al giorno dopo l'evento, usi illimitati, ingresso diretto |

## Identità

- Chi riceve il link: **nome → dentro**, anche dal browser, senza APK né registrazione (account anonimo).
- L'app propone (senza obbligare) di salvare l'accesso con email o Google.
- Gli altri vedono **solo il nome**: mai email, mai posizione.
- Account anonimi senza gruppi e non usati da 60 giorni: cancellati da soli.

## Inviti

- Link + codice di 8 caratteri senza caratteri ambigui (0/O, 1/I): ~800 miliardi di combinazioni.
- Massimo 10 tentativi sbagliati all'ora per telefono.
- Revoca e "Rigenera link"; il proprietario può rimuovere un membro, che da quel momento non vede più niente.
- Il codice famiglia fisso di oggi viene sostituito dagli inviti (chi è dentro resta dentro).

## Ruoli

- **Proprietario**: invita, approva, rimuove, rinomina, chiude i conti, cancella il gruppo; può passare il ruolo. Se esce, passa a chi è dentro da più tempo.
- **Membro**: aggiunge e prende prodotti, segna spese. Toglie solo i prodotti che ha aggiunto e che nessuno ha ancora preso.

## Struttura dati

```mermaid
erDiagram
  GRUPPI ||--o{ MEMBRI : "chi c'è"
  GRUPPI ||--o{ INVITI : "link"
  GRUPPI ||--o{ RICHIESTE : "da approvare"
  GRUPPI ||--o{ LISTE : "liste"
  LISTE ||--o{ PRODOTTI_LISTA : "una riga per prodotto"
  GRUPPI ||--o{ SPESE_GRUPPO : "chi ha pagato"
  GRUPPI { uuid id PK text tipo "famiglia evento" text nome text emoji date data_evento date scade_il uuid creato_da }
  MEMBRI { uuid gruppo PK uuid persona PK text ruolo "proprietario membro" text nome_visibile timestamptz entrato_il }
  INVITI { text codice PK uuid gruppo timestamptz scade_il int usi_massimi int usi bool serve_approvazione bool revocato }
  RICHIESTE { uuid gruppo PK uuid persona PK text nome text stato "attesa accettata rifiutata" }
  LISTE { uuid id PK uuid gruppo text nome uuid creata_da }
  PRODOTTI_LISTA { uuid id PK uuid lista text prodotto numeric quantita uuid aggiunto_da uuid lo_prende text dove text stato "da prendere preso mancava" numeric prezzo_pagato }
  SPESE_GRUPPO { uuid id PK uuid gruppo uuid pagato_da numeric importo text nota date data }
```

- **Una riga per prodotto** (non un blocco unico come oggi): più persone aggiungono e spuntano insieme senza sovrascriversi, in tempo reale.
- Regole di accesso: una funzione "sei membro di questo gruppo?". Salvadanaio, storico e ricette restano legati alla **famiglia**.
- Migrazione: la famiglia di oggi diventa un gruppo di tipo famiglia, la lista di famiglia una lista del gruppo. Spesa in corso, tappe (#2), "Ti do una mano" (#4) e richieste (#11) restano, collegate al gruppo.

## Funzionalità del gruppo evento

1. **Lista** condivisa, prodotti dal catalogo o scritti a mano; su ogni riga **"Lo prendo io"** e l'iniziale di chi lo prende.
2. **"Cosa conviene prendere a me?"**: il motore di "Ti do una mano" calcola, per chi lo chiede, dove e cosa prendere partendo da **dove si trova lui** (nessuna posizione condivisa).
3. Stato in diretta: preso · mancava · ancora da prendere.
4. **Conti**: ognuno segna quanto ha pagato; parti uguali tra chi partecipa (esclusioni possibili); pareggio col minimo di passaggi ("Luca → Augusto 12,50 €"); "Segna come saldato". I soldi non passano dall'app.
5. **Fine evento**: archiviato (sola lettura), cancellato dopo 60 giorni.

## Esperienza d'uso

- Scheda **Lista**: in alto il selettore **"La mia lista ▾"** → *Famiglia*, *Festa di sabato*, *+ Nuovo gruppo*. Le schede restano 4.
- **Profilo › Gruppi**: membri, inviti, approvazioni, uscita, archivio.
- Arrivo dal link: *"Augusto ti invita a «Festa di sabato» · Il tuo nome · Entra"* → subito la lista.
- Colore ed emoji del gruppo in testata, per non sbagliare lista.
- Notifiche per gruppo, silenziabili gruppo per gruppo.

## Fasi

| Fase | Contenuto | Visibile | APK |
|---|---|---|---|
| F1 | Struttura gruppi, migrazione famiglia, nuove regole di accesso | no | no |
| F2 | Inviti nuovi (scadenza, approvazione, revoca), ingresso ospite dal browser | sì | forse (aprire i link direttamente nell'app) |
| F3 | Gruppi evento, lista per righe in tempo reale, "Lo prendo io" | sì | no |
| F4 | "Cosa conviene prendere a me?" per ognuno | sì | no |
| F5 | Conti e pareggio | sì | no |
| F6 | Archivio, pulizia automatica, account anonimi | in parte | no |

Ogni fase si prova prima di passare alla successiva.

## Com'è venuto (14 ottobre 2026)

| Fase | Issue | Stato |
|---|---|---|
| F1 Struttura e regole di accesso | #12 | ✅ |
| F2 Inviti (scadenza, approvazione in famiglia, revoca, ingresso dal browser, "Sono Luca, rientro") | #13 | ✅ |
| F3 Gruppi evento, lista in tempo reale, "Lo prendo io" | #14 | ✅ |
| F3b La lista del gruppo nella scheda Lista; chi aggiunge (tutti / solo chi l'ha creato, gli altri propongono); la mia parte nella mia spesa; scontrino diviso tra me e il gruppo | #21 | ✅ |
| F4 "Cosa conviene prendere a me?" | #15 | ✅ |
| F5 Conti: a fine spesa chi ha comprato corregge lo scontrino (righe o totale) e lo manda al gruppo; i conti si aggiornano man mano; "Luca dà 1 €, Mario riceve 23 €"; una famiglia è un conto solo | #16 | ✅ |
| F6 Chi esce per ultimo **archivia**; Profilo › Gruppi › Archiviati con Ripristina / Elimina | #17 | ✅ in parte (riattivazione con nuovi inviti: rimandata) |
| Modalità partecipante | #23 | ✅ |

Differenze rispetto al piano:
- La lista dei gruppi sta nella scheda **Lista** come chip ("🧺 La mia lista · 🎉 Festa · ＋ Nuovo gruppo"), non in un menu a tendina.
- Il gruppo dura **Sempre** (gruppo fisso), **Oggi** o fino a un giorno scelto col calendario.
- I prodotti del gruppo che prendo io entrano nella mia spesa ma **non nel mio Salvadanaio**: vanno nei conti del gruppo.

## Modalità partecipante (#23)

Chi entra con l'invito a un **gruppo** senza aver mai usato l'app per sé (lista vuota, nessun preferito, nessun budget, Salvadanaio vuoto):
- ha tutto quello che serve al gruppo: lista e proposte, "Lo prendo io", la sua parte nella sua lista, Trova la spesa migliore, spesa in corso, conti;
- **Vicino a me**, **Salvadanaio**, **Risparmio carburante**, **Volantini**, **Ricette**, **Spesa abituale**, **Nuovo gruppo** restano **visibili ma ingrigiti** (🔒); un tocco apre "È nell'app completa" con cosa fanno;
- **Usa l'app completa** (gratis, un tocco) sblocca tutto; gruppi e liste restano.

I ruoli stanno in `frontend/src/features.ts` (`completo`, `partecipante`): per aggiungerne altri basta toccare `FEATURES` e `LOCKED`. Il modello economico (gratis, Premium, pubblicità) è una decisione separata.

## Novità (20 ottobre 2026)

- **✨ Organizza la festa** (#46): tipo di evento + adulti e bambini → lista con le quantità (bambini mezza porzione, niente alcolici); «Ricalcola la festa» aggiorna solo la differenza, conta quello già preso e avvisa se un prodotto lo prende un altro. Anche nella lista personale (#67).
- **💰 Cassa comune** (#47): budget in tutto o a testa; speso/budget, a testa finora, stima della lista da comprare, avviso se uno scontrino fa sforare.
- **🎒 Da portare** (#50): righe che non si comprano, «Lo porto io», idee per tipo di festa, valore facoltativo nei conti.
- **Pareggi confermati** (#56): chi dà tocca «Ho dato» (da confermare), chi riceve «Ricevuto» o «Confermo» / «Non li ho». Mai più del debito, solo tra persone dei conti.
- **Chi esce resta nei conti** come «Nome (uscito)»; prima di uscire l'app avvisa se hai soldi da dare o avere (#57).
- **Rientro con l'ok** (#58): «Sono Luca, rientro» è una richiesta; nella lista del gruppo il proprietario vede «Sì, è lui / Non è lui». Nessuno si conferma da solo.
- **Nomi** (#74): chi entra con l'invito scrive il suo nome; mai la parte dell'email.
- **La famiglia** non usa più Invia/Scarica: ha la **lista di casa** in diretta (#91).
