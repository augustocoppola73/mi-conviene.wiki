# Database (Supabase)

Il database è un Postgres su Supabase. Le tabelle stanno nello schema `public`; gli account nello schema `auth` (gestito da Supabase). Il codice che le crea è in `supabase/schema.sql` più le patch `patch_001` … `patch_026` (prove in `supabase/tests/`).

**Tre regole di fondo**
1. Ognuno vede i dati suoi; la **famiglia** condivide spesa in corso, lista, ricette, reparti, salvadanaio e storico. I **gruppi** (feste, cene, coinquilini) condividono solo le loro liste, spese e conti: mai salvadanaio, storico o ricette.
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
| `profiles` | Il **profilo** di ogni account: nome mostrato (scritto dalla persona, mai preso dall'email), famiglia, preferenze (`prefs.notify` = notifiche; `prefs.app` = preferenze dell'app che seguono la persona su ogni telefono). Si crea da solo alla prima entrata (`handle_new_user`) | Io e la mia famiglia |
| `saving_goals` | L'**obiettivo di risparmio**: uno per famiglia (o per persona senza famiglia); entrando in famiglia passa alla famiglia · patch 020, 024 | Io o la mia famiglia |
| `families` | La **famiglia**, con il suo **codice di invito**. Una persona sta in una famiglia sola | I membri |
| `device_links` | **Codici "Collega questo telefono"**: 8 caratteri, validi 10 minuti, usati una volta | Solo la funzione `collega` |
| `push_tokens` | I **telefoni** dove mandare le notifiche (uno per dispositivo) | Solo i miei |

### La spesa
| Tabella | A cosa serve | Chi la vede |
|---|---|---|
| `lists` | La **lista in preparazione**, sincronizzata tra i miei dispositivi | Solo io |
| `home_list_items` | La **lista di casa** della famiglia, una riga per prodotto, **in diretta** (realtime); chi l'ha aggiunto (`added_by`) · patch 025 | La famiglia |
| `family_lists` | Vecchia lista «inviata» della famiglia (non più usata dall'app; copiata nella lista di casa) | La famiglia |
| `shops` | La **spesa in corso**: negozio scelto, prodotti da spuntare, chi l'ha presa in carico (`taken_by`), stato. Le spunte arrivano **in tempo reale** agli altri | Io e la famiglia |
| `savings` | Il **salvadanaio**: a fine spesa, quanto hai speso e risparmiato; `verified` se confermato con lo scontrino | Io e la famiglia (solo io cancello) |
| `history` | Lo **storico** delle spese confermate: abitudini e budget suggerito | Io e la famiglia |
| `recipes` | Le **ricette** personali o importate da link, condivise in famiglia | Io e la famiglia |
| `aisles` | L'**ordine dei reparti** imparato per ogni negozio (robusto ai prodotti dimenticati e ripresi dopo), usato anche dalla Lista per il primo preferito | La famiglia |

Colonne aggiunte a `shops`: `stops` (le **tappe** della spesa in due negozi; `by` = chi ha preso una parte con "Ti do una mano"), `taken_by.request` / `declined` (richieste di prendere la spesa). `shops.group_receipts`: gli scontrini per i gruppi nati da quella spesa.

### Gruppi (patch 010–017)
| Tabella | A cosa serve | Chi la vede |
|---|---|---|
| `families` | Ora sia la **famiglia** (`kind = famiglia`) sia i **gruppi** (`kind = evento`), con nome, emoji, data, chi aggiunge (`add_policy`: tutti / solo chi l'ha creato), `archived_at` | I membri |
| `group_members` | Chi è nel gruppo, ruolo (proprietario / membro), notifiche silenziate, escluso dalla divisione | I membri |
| `group_invites` · `invite_attempts` | **Inviti** con scadenza, usi, revoca; tentativi (contro chi prova codici a caso) | Chi li ha creati / il database |
| `group_join_requests` | Richieste di entrare in **famiglia** da approvare | Proprietario e richiedente |
| `group_lists` · `group_list_items` | La **lista del gruppo**, una riga per prodotto: stato (proposto, da prendere, preso, mancava) e chi lo prende ("Lo prendo io") | I membri |
| `group_expenses` · `group_settlements` | **Conti**: scontrini del gruppo (da confermare / confermati, con righe) e pareggi («Luca dà 12 € a Mario»): `status` da confermare / confermato, li conferma chi riceve · patch 023 | I membri |

Colonne aggiunte (patch 021–022): `families.budget` e `budget_per_head` (**cassa comune**), `group_list_items.kind` = compra / **porta** («da portare»), `group_join_requests.rejoin_as` (richiesta di **rientro** da confermare).

### Prodotti scritti a mano (patch 018–019)
| Tabella | A cosa serve | Chi la vede |
|---|---|---|
| `custom_prices` | **Prezzo per negozio** dei prodotti scritti a mano (`custom:…`), della famiglia o della persona | Letti da tutti con `custom_prices_all` (l'ultimo per negozio, con "è mio"); scritti con `save_custom_price` |
| `community_products` · `community_product_users` | Il **catalogo di tutti** dei prodotti scritti a mano: nome, reparto, quante persone l'hanno aggiunto. Filtro sui nomi (`custom_name_ok`: niente parolacce, link, numeri di telefono) | Tutti (scritti con `register_custom_product`) |

### Prezzi e carburanti
| Tabella | A cosa serve | Chi la scrive |
|---|---|---|
| `product_prices` | Prezzi **Open Prices** aggregati, uno per insegna e prodotto (sovrascritti ogni notte) | Robot notturno |
| `fuel_stations` | **Tutti i distributori italiani** (circa 21.000) con i prezzi di oggi | Robot notturno |
| `user_prices` | **Prezzi visti** dagli utenti (scontrino, scaffale, offerte con scadenza). Li leggono tutti, ma **senza** chi li ha visti (colonna `user_id` non leggibile). Controlli all'inserimento: data non futura, offerte al massimo 2 mesi, prezzi fuori scala scartati, niente utenti senza account, 300 al giorno · patch 022, 026 | Ogni utente i suoi |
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
| `create_invite`, `invite_preview`, `join_with_invite`, `revoke_invite`, `decide_join_request`, `rejoin_as` | **Inviti**: crea, anteprima, entra, revoca, approva; rientra come te stesso |
| `create_group`, `update_group`, `leave_group`, `my_groups`, `my_archived_groups`, `restore_group`, `delete_group` | **Gruppi**: chi esce per ultimo **archivia** (non cancella); si ripristinano o si cancellano da Profilo › Gruppi |
| `my_group_items`, `shop_group_sync` | I prodotti che prendo io per i gruppi; a fine spesa li segna presi e prepara lo scontrino del gruppo |
| `confirm_group_expense`, `group_balances`, `settle_group`, `set_split_excluded` | **Conti**: conferma scontrino (righe o totale), saldi (una famiglia = un conto), pareggio, escludere qualcuno |
| `trg_group_item_guard`, `trg_group_*_notify` | Regole sulla lista del gruppo e avvisi del gruppo |
| `save_custom_price`, `custom_prices_all`, `register_custom_product`, `custom_name_ok` | **Prodotti scritti a mano**: prezzi per negozio e catalogo di tutti |
| `set_saving_goal` | **Obiettivo di risparmio** (della famiglia se c'è) |
| `set_group_budget` | **Cassa comune**: budget in tutto o a testa |
| `confirm_settlement`, `delete_settlement`, `same_account`, `is_me_or_family` | **Pareggi**: chi riceve conferma o dice «Non li ho»; annullare |
| `do_rejoin`, `group_pending_requests`, `rejoin_key` | **Rientro** con l'ok del proprietario; l'anteprima dell'invito usa chiavi, non gli id |
| `set_app_prefs`, `my_app_profile` | **Preferenze online** e profilo (nome, famiglia) all'avvio |
| `trg_owner_family_guard`, `trg_shop_status_guard`, `trg_user_price_check` | **Regole**: spesa e ricette solo nella mia famiglia; la spesa la chiude una volta sola chi la fa; controllo dei prezzi visti |

## Pulizia automatica

| Cosa | Regola |
|---|---|
| Storico | Si tengono le ultime **100** spese per persona |
| Salvadanaio | Le ultime **100** voci per persona |
| Spesa in corso | **Una sola** attiva per persona (la precedente diventa `replaced`); delle finite si tengono le ultime **10** |
| Spese abbandonate | Dopo **30 giorni** senza modifiche diventano `cancelled` (di notte) |
| Prezzi visti | Gli ultimi **4** per persona, insegna, prodotto e tipo |
| Offerte | Cancellate il giorno dopo la scadenza (di notte) |

## Cosa succede se cancelli un account

Cancellando un utente in **Authentication › Users** spariscono da sole tutte le sue righe (profilo, liste, spese, salvadanaio, ricette, telefoni, prezzi visti). La famiglia resta per gli altri membri.

## Sicurezza (sessione QA, ottobre 2026)

Due giri di tester hanno provato a forzare le regole con le API. Chiuso: spese/ricette nella famiglia di altri, prezzi falsi, privacy dei prezzi, lista del gruppo cancellabile, rientro senza conferma, pareggi forzati o doppi, chiusure doppie della spesa. Le prove sono negli script di `supabase/tests/` e nella prova completa `frontend/e2e/e2e.mjs`.

## Numeri di oggi (14 ottobre 2026)

4 profili · 1 famiglia · 2 gruppi attivi · 2 telefoni registrati per le notifiche · 6 voci nel Salvadanaio · 37 prezzi Open Prices · 39 prezzi visti · 5 prodotti scritti a mano nel catalogo di tutti (5 prezzi) · 20.908 distributori.
