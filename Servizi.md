# Servizi

Tutti i servizi sono su piani **gratuiti** e gli account sono a nome di Augusto.

```mermaid
mindmap
  root((Mi Conviene))
    Servizi nostri
      Supabase
        Database
        Accesso
        Funzioni collega e notifica
      Cloudflare
        Versione web
        Aggiornamenti app
        Loghi
      GitHub
        Codice
        APK
        Robot prezzi
      Firebase
        Notifiche push
    Dati pubblici
      OpenStreetMap
        Negozi e parcheggi
        Indirizzi
        Mappa
      MIMIT
        Carburanti
      Open Prices
        Prezzi prodotti
      Wikibooks
        Ricette
```

## Supabase · il cervello condiviso
Progetto `tkzbradzyuhcgkfkktlx` · https://supabase.com/dashboard

| Parte | Cosa fa |
|---|---|
| **Accesso (Auth)** | Accesso con email (link), oppure **anonimo**: si entra con un invito (nome → dentro) o con un codice per collegare un telefono. Il vecchio codice famiglia fisso non vale più |
| **Database (Postgres)** | `profiles`, `families` (famiglia e gruppi), `group_*` (membri, inviti, liste, conti), `family_lists`, `lists`, `shops` (spese in corso), `savings` (salvadanaio), `history`, `recipes`, `product_prices`, `user_prices`, `custom_prices`, `community_products`, `fuel_stations`, `push_tokens`, `aisles`, `meta`, `device_links`. Vedi [Database](Database) |
| **Tempo reale** | Liste dei gruppi, conti e spesa in corso arrivano subito agli altri telefoni |
| **Regole di accesso (RLS)** | Ognuno vede solo i dati suoi e della sua famiglia |
| **Funzione `collega`** | Crea e riscatta i codici per collegare un telefono (l'ingresso in famiglia ora passa dagli inviti nel database) |
| **Funzione `notifica`** | Riceve l'evento dal database, sceglie i destinatari (famiglia o membri del gruppo non silenziati), manda la notifica tramite Firebase |
| **Trigger** | Quando cambia una lista o una spesa, il database chiama `notifica` (`patch_005_notifiche.sql`) |

Lo schema del database è in `supabase/schema.sql` più le patch `patch_001` … `patch_019`. Le patch si applicano dal PC con l'API di gestione di Supabase (`SUPABASE_ACCESS_TOKEN`).

## Cloudflare Workers · sito e aggiornamenti
https://mi-conviene.augustocoppola.workers.dev

- Ospita la **versione web** dell'app.
- Fa da **server degli aggiornamenti** (`/api/ota/manifest`): l'app installata scarica da qui le nuove versioni senza reinstallare.
- Pubblica `android-latest.json`, che dice all'app se c'è un **APK nuovo**.
- Ospita i **loghi** delle insegne (`/logos/*.png`).
- Si **ricostruisce da solo** a ogni modifica su GitHub (Workers Builds, circa 3 minuti).
- Configurazione: `frontend/wrangler.jsonc`. Interruttore di emergenza: `OTA_MODE` (`on` / `rollback`).

## GitHub · codice e automatismi
https://github.com/augustocoppola73/mi-conviene

- **Codice** dell'app (ramo `main`).
- **APK** da scaricare (ramo `apk`).
- **Robot notturno** (`.github/workflows/aggiorna-prezzi.yml`): ogni giorno alle 4:17 UTC carica su Supabase i prezzi dei carburanti MIMIT e i prezzi Open Prices. Si può avviare a mano da *Actions*.

## Firebase · notifiche push
Progetto `mi-conviene` · https://console.firebase.google.com

- **Cloud Messaging** consegna le notifiche ai telefoni Android, anche ad app chiusa.
- Lo usa solo la funzione `notifica`, con la chiave dell'account di servizio salvata su Supabase.

## Dati pubblici

| Fonte | Cosa ci prendiamo | Come |
|---|---|---|
| **OpenStreetMap · Overpass** | Supermercati vicini (14 insegne più tutti gli altri) e parcheggi, fino a **20 km** in Vicino a me (filtro "Solo con prezzi", la posizione segue mentre ti sposti, nuovi tentativi se Overpass non risponde) | Dall'app, risultati tenuti 7 giorni per zona |
| **OpenStreetMap · Nominatim** | Indirizzo scritto → coordinate | Dall'app |
| **OpenStreetMap · tile** | Le immagini della mappa | Dall'app |
| **MIMIT** | Prezzi dei carburanti per distributore | Robot notturno su GitHub |
| **Open Prices** (Open Food Facts) | Prezzi reali segnalati dalle persone | Robot notturno su GitHub |
| **Wikibooks** | Ricette | Scaricate una volta (`scripts/scarica_ricette_wikibooks.py`) |
| **Fluent Emoji** (Microsoft, licenza MIT) | Disegni dei prodotti per le icone della lista | Dentro l'app (`frontend/assets/food`, licenza nella stessa cartella) |
| **Google** | Icone delle insegne minori; Google Maps per "Portami lì" | Dall'app |

Dove manca un prezzo reale, l'app usa le **stime per insegna** (livelli di prezzo da Altroconsumo).

## Costi e limiti

| Servizio | Oggi | Da sapere |
|---|---|---|
| Supabase | Gratis | Le email di accesso hanno limiti bassi: con tanti utenti serve un servizio email proprio |
| Cloudflare | Gratis | Un file non può superare 25 MB: per questo l'APK sta su GitHub |
| GitHub | Gratis | Il repository è pubblico: si vede il codice, mai le chiavi |
| Firebase | Gratis | Solo Android; per iPhone servirebbe Apple |
| Dati pubblici | Gratis | Regole di uso corretto: l'app si identifica e tiene i risultati in memoria |
| Play Store (futuro) | ~25 $ una volta | Servono informativa privacy, cancellazione account, niente banner "Scarica APK" |
