# Percorsi

Cosa succede, passo per passo, nei momenti principali.

## 1 · Trova la spesa migliore

```mermaid
sequenceDiagram
  autonumber
  actor U as Tu
  participant A as App (telefono)
  participant O as OpenStreetMap
  participant S as Supabase
  participant G as Google Maps

  Note over A,S: All'avvio
  A->>S: prezzi dei prodotti
  S-->>A: listino (tenuto in memoria)
  U->>A: lista della spesa
  A->>O: supermercati e parcheggi vicini
  O-->>A: negozi (in memoria 7 giorni per zona)
  A->>S: distributori di zona
  S-->>A: prezzi carburante MIMIT
  Note over A: Calcola il costo in ogni negozio<br/>viaggio e carburante inclusi
  A-->>U: negozio migliore, risparmio, parcheggio
  U->>G: Portami lì
```

## 2 · Moira finisce la spesa → ti arriva la notifica

```mermaid
sequenceDiagram
  autonumber
  participant M as App di Moira
  participant DB as Database Supabase
  participant N as Funzione "notifica"
  participant F as Firebase
  participant T as Il tuo telefono

  M->>DB: spesa segnata come finita
  DB->>N: trigger: evento "finita"
  Note over N: controlla il segreto<br/>niente raffiche (max 1 ogni qualche minuto)
  N->>DB: chi è in famiglia e vuole questo avviso?
  N->>F: invia (account di servizio)
  F->>T: ✅ Moira ha finito la spesa da Conad
  T->>T: tocco → si apre il Salvadanaio
```

Gli avvisi possibili:
- **famiglia**: lista condivisa, spesa preparata, presa in carico, finita; **richiesta** di prenderla, **accettata**, **rifiutata**, **lasciata**; **aiuto** ("Ti do una mano") e aiuto lasciato; qualcuno chiede di **entrare** e viene accettato;
- **gruppi**: novità nella **lista** del gruppo, **proposte** (se aggiunge solo chi l'ha creato), chi **entra** o **rientra**, **conti** (scontrino confermato, pareggio).

Ognuno si può spegnere dal Profilo; nei gruppi c'è anche "silenzia questo gruppo".

## 3 · Chi fa la spesa (famiglia)

1. Confermata la spesa nei Risultati, diventa la **spesa in corso**, libera.
2. Chi va in negozio la **prende in modo esplicito** ("La prendo io"): gli altri vedono chi la sta facendo.
3. Chi vuole prenderla mentre la fa un altro **chiede**: l'altro risponde con un tocco (accetta / rifiuta). Se non risponde entro **15 minuti** si può prendere.
4. **Spesa in due negozi**: la spesa ha due tappe (`shops.stops`), ogni prodotto sa in quale tappa si prende.
5. **Ti do una mano**: un familiare vicino a un altro negozio prende una parte (una tappa con `by` = lui); i prodotti di quella tappa li smarca solo lui.
6. In negozio le **card** si toccano e vanno nel carrello; il tondino **€** segna il prezzo visto (anche dei prodotti scritti a mano). A fine spesa lo scontrino calcolato diventa quello di ciò che è finito nel carrello, coi prezzi visti.

## 4 · Entrare in famiglia, in un gruppo o collegare un telefono

```mermaid
sequenceDiagram
  autonumber
  participant V as Telefono già dentro
  participant C as Funzione "collega"
  participant N as Telefono nuovo

  V->>C: crea codice
  C-->>V: codice di 8 caratteri (10 minuti)
  V-->>N: lo leggi o lo invii
  N->>C: riscatta il codice
  C-->>N: accesso monouso
  Note over N: entra con lo stesso account,<br/>senza email
```

**Inviti** (famiglia e gruppi): un link con codice che **scade** (famiglia 48 ore e un uso, con **approvazione**; gruppi fino al giorno dopo l'evento, ingresso diretto), che si può **revocare**. Chi non ha l'app apre il link dal browser, scrive il nome ed entra (account anonimo); chi era già nel gruppo può **rientrare** come se stesso ("Sono Luca"). Il vecchio codice famiglia fisso non vale più.

Chi entra con l'invito a un **gruppo** senza aver mai usato l'app per sé è in **modalità partecipante**: ha tutto quello che serve al gruppo; Vicino a me, Salvadanaio, carburante, volantini, ricette restano visibili ma ingrigiti e un tocco su "Usa l'app completa" sblocca tutto.

## 5 · I prezzi di ogni notte

```mermaid
flowchart LR
  T["⏰ 4:17 UTC"] --> R["Robot GitHub<br/>aggiorna_prezzi_supabase.py"]
  M["MIMIT<br/>carburanti"] --> R
  P["Open Prices<br/>prodotti"] --> R
  R -->|"scrive"| S[("Supabase<br/>fuel_stations<br/>product_prices")]
  S -->|"all'avvio"| A["App"]
```

## 6 · Prezzi dei prodotti scritti a mano

- In negozio si segna il prezzo con **€**; resta **per quel negozio** (`custom_prices`) e lo vedono tutti (l'ultimo visto).
- Il prodotto entra nel **catalogo di tutti** (`community_products`, con filtro sui nomi): chi lo cerca lo trova con ✍️.
- Nei Risultati questi prezzi stanno **fuori dal confronto** tra negozi: dove nessuno li ha visti c'è "da verificare sul posto".
- Nel Salvadanaio, i prezzi veri scritti dopo entrano nel **previsto**, così la verifica col pagato torna.
