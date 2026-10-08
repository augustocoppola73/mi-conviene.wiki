# Database (Supabase)

Il database è un Postgres su Supabase. Le tabelle stanno nello schema `public`; gli account nello schema `auth` (gestito da Supabase). Il codice che le crea è in `supabase/schema.sql` più le patch `patch_001` … `patch_005`.

**Tre regole di fondo**
1. Ognuno vede i dati suoi; la **famiglia** condivide spesa in corso, lista, ricette, reparti, salvadanaio e storico.
2. I **dati pubblici** (prezzi, carburanti) li leggono tutti, ma li scrive solo il robot notturno con la chiave segreta.
3. Lo **spazio resta sotto controllo**: dove si può si sovrascrive, e le tabelle che crescono si potano da sole.

## Come sono collegate

```mermaid
erDiagram
  AUTH_USERS ||--|| PROFILES : "ha"
  FAMILIES |o--o{ PROFILES : "membri"
  FAMILIES ||--o| FAMILY_LISTS : "lista condivisa"
  AUTH_USERS ||--o| LISTS : "lista personale"
  AUTH_USERS ||--o{ SHOPS : "spese in corso"
  FAMILIES |o--o{ SHOPS : "visibili in famiglia"
  SHOPS |o--o| SAVINGS : "a fine spesa"
  AUTH_USERS ||--o{ SAVINGS : "salvadanaio"
  AUTH_USERS ||--o{ HISTORY : "storico"
  AUTH_USERS ||--o{ RECIPES : "ricette"
  FAMILIES |o--o{ RECIPES : "condivise"
  AUTH_USERS ||--o{ PUSH_TOKENS : "telefoni"
  AUTH_USERS ||--o{ DEVICE_LINKS : "codici collega"
  AUTH_USERS ||--o{ USER_PRICES : "prezzi visti"
  FAMILIES ||--o{ NOTIFY_LOG : "ultime notifiche"

  AUTH_USERS { uuid id PK "account Supabase" text email "vuota se anonimo" }
  PROFILES { uuid id PK "= account" text display_name "nome mostrato" uuid family_id FK jsonb prefs "es. notifiche on/off" }
  FAMILIES { uuid id PK text code "codice invito" uuid created_by }
  FAMILY_LISTS { uuid family_id PK jsonb items "prodotti" uuid updated_by }
  LISTS { uuid user_id PK jsonb items }
  SHOPS { uuid id PK text store_name text status "active done cancelled replaced" jsonb items "con le spunte" jsonb taken_by "chi la fa" uuid saving_id }
  SAVINGS { uuid id PK text store_id bool verified "scontrino controllato" jsonb data "dettaglio e risparmio" }
  HISTORY { uuid id PK jsonb items numeric total_cost }
  RECIPES { uuid id PK text name int servings jsonb ingredients text url }
  PUSH_TOKENS { text token PK uuid user_id text platform }
  DEVICE_LINKS { text code PK uuid user_id timestamptz expires_at }
  USER_PRICES { uuid id PK text store_id text product_id text kind "normale offerta variante" numeric ref_price date promo_until }
  NOTIFY_LOG { uuid family_id PK text kind PK timestamptz at }
```

Le tabelle **pubbliche** non sono legate agli utenti:

```mermaid
erDiagram
  PRODUCT_PRICES { text store_id PK "insegna" text product_id PK numeric normal_price numeric promo_price text source int observations }
  FUEL_STATIONS { text id PK "id MIMIT" text brand double lat double lon jsonb prices "per carburante" }
  META { text key PK "prices_status" jsonb value }
  AISLES { uuid owner_id PK "famiglia o persona" text store_id PK jsonb ranks "ordine reparti" }
  APP_SECRETS { text key PK "notify_secret" text value }
```

## Le tabelle, una per una

### Persone e famiglia
| Tabella | A cosa serve | Chi la vede |
|---|---|---|
| `auth.users` | L'**account**: con email, oppure **anonimo** (si entra senza registrarsi). Gestita da Supabase | Solo Supabase |
| `profiles` | Il **profilo** di ogni account: nome mostrato, famiglia, preferenze (`prefs`, per esempio quali notifiche ricevere). Si crea da solo alla prima entrata (`handle_new_user`) | Io e la mia famiglia |
| `families` | La **famiglia**, con il suo **codice di invito**. Una persona sta in una famiglia sola | I membri |
| `device_links` | **Codici "Collega questo telefono"**: 8 caratteri, validi 10 minuti, usati una volta | Solo la funzione `collega` |
| `push_tokens` | I **telefoni** dove mandare le notifiche (uno per dispositivo) | Solo i miei |

### La spesa
| Tabella | A cosa serve | Chi la vede |
|---|---|---|
| `lists` | La **lista in preparazione**, sincronizzata tra i miei dispositivi | Solo io |
| `family_lists` | La **lista condivisa** della famiglia | La famiglia |
| `shops` | La **spesa in corso**: negozio scelto, prodotti da spuntare, chi l'ha presa in carico (`taken_by`), stato. Le spunte arrivano **in tempo reale** agli altri | Io e la famiglia |
| `savings` | Il **salvadanaio**: a fine spesa, quanto hai speso e risparmiato; `verified` se confermato con lo scontrino | Io e la famiglia (solo io cancello) |
| `history` | Lo **storico** delle spese confermate: abitudini e budget suggerito | Io e la famiglia |
| `recipes` | Le **ricette** personali o importate da link, condivise in famiglia | Io e la famiglia |
| `aisles` | L'**ordine dei reparti** imparato per ogni negozio, così la lista segue il percorso tra gli scaffali | La famiglia |

### Prezzi e carburanti
| Tabella | A cosa serve | Chi la scrive |
|---|---|---|
| `product_prices` | Prezzi **Open Prices** aggregati, uno per insegna e prodotto (sovrascritti ogni notte) | Robot notturno |
| `fuel_stations` | **Tutti i distributori italiani** (circa 21.000) con i prezzi di oggi | Robot notturno |
| `user_prices` | **Prezzi visti** dagli utenti (scontrino, scaffale, offerte con scadenza). Li leggono tutti | Ogni utente i suoi |
| `meta` | Stato dell'ultimo aggiornamento dei prezzi (`prices_status`) | Robot notturno |

### Notifiche e servizio
| Tabella | A cosa serve |
|---|---|
| `notify_log` | L'ultima notifica per famiglia e tipo: evita le raffiche |
| `app_secrets` | Il segreto condiviso tra database e funzione `notifica`. Nessuna regola di accesso: l'app non può leggerlo |

## Funzioni nel database

| Funzione | Cosa fa |
|---|---|
| `create_family`, `join_family`, `leave_family`, `family_members` | Crea, entra, esce dalla famiglia; elenco dei membri |
| `my_family`, `in_my_family` | Usate dalle regole di accesso per sapere chi è in famiglia |
| `handle_new_user` | Crea il profilo al primo accesso |
| `fuel_near` | Distributori in un riquadro attorno a un punto (l'app poi calcola le distanze vere) |
| `user_id_by_email` | Serve alla funzione `collega` per sapere se un'email ha già un account (solo chiave segreta) |
| `send_family_notification`, `trg_shop_notify`, `trg_family_list_notify`, `test_my_notification` | Le notifiche (vedi [Percorsi](Percorsi)) |
| `trim_history`, `trim_savings`, `trim_shops`, `trim_user_prices` | **Pulizia automatica** a ogni inserimento (sotto) |
| `nightly_cleanup` | **Pulizia notturna**, chiamata dal robot dei prezzi |

## Pulizia automatica

| Cosa | Regola |
|---|---|
| Storico | Si tengono le ultime **100** spese per persona |
| Salvadanaio | Le ultime **100** voci per persona |
| Spesa in corso | **Una sola** attiva per persona (la precedente diventa `replaced`); delle finite si tengono le ultime **10** |
| Spese abbandonate | Dopo **30 giorni** senza modifiche diventano `cancelled` (di notte) |
| Prezzi visti | Gli ultimi **4** per insegna, prodotto e tipo |
| Offerte | Cancellate il giorno dopo la scadenza (di notte) |

## Cosa succede se cancelli un account

Cancellando un utente in **Authentication › Users** spariscono da sole tutte le sue righe (profilo, liste, spese, salvadanaio, ricette, telefoni, prezzi visti). La famiglia resta per gli altri membri.

## Numeri di oggi (8 ottobre 2026)

2 profili (Augusto e Moira) in 1 famiglia · 1 telefono registrato per le notifiche · 37 prezzi Open Prices · 20.950 distributori.
