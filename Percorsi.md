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

Gli avvisi possibili: **lista** condivisa, **spesa** preparata, spesa **presa** in carico, spesa **finita**. Ognuno si può spegnere dal Profilo.

## 3 · Entrare in famiglia o collegare un telefono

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

L'invito in famiglia funziona allo stesso modo: codice famiglia (+ email facoltativa) → la funzione crea l'account o lo aggiunge alla famiglia.

## 4 · I prezzi di ogni notte

```mermaid
flowchart LR
  T["⏰ 4:17 UTC"] --> R["Robot GitHub<br/>aggiorna_prezzi_supabase.py"]
  M["MIMIT<br/>carburanti"] --> R
  P["Open Prices<br/>prodotti"] --> R
  R -->|"scrive"| S[("Supabase<br/>fuel_stations<br/>product_prices")]
  S -->|"all'avvio"| A["App"]
```
