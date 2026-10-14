# Codice

```mermaid
flowchart LR
  subgraph R["repository mi-conviene"]
    direction TB
    F["<b>frontend/</b><br/>app Expo / React Native"]
    B["<b>backend/</b><br/>motore Python originale<br/>(modalità locale e test)"]
    S["<b>supabase/</b><br/>schema, patch, funzioni"]
    SC["<b>scripts/</b><br/>robot prezzi, ricette, test"]
    D["<b>docs/</b><br/>documentazione"]
    W["<b>.github/workflows/</b><br/>robot notturno"]
  end
  style R fill:#F4F8F2,stroke:#4F6B4A
```

## frontend/

| Percorso | Cosa contiene |
|---|---|
| `src/app/(tabs)/` | Le schede: **Lista**, **Vicino a me**, **Salvadanaio**, **Altro** (da qui **Profilo** e **Volantini**); Risultati si apre dalla Lista |
| `src/app/spesa.tsx` · `gruppo/[id].tsx` · `volantini.tsx` · `ricette.tsx` | Spesa in corso (card), pagina del gruppo (Lista / Conti), volantini, ricette |
| `src/engine/split.ts` | Spesa in **due negozi** e "Ti do una mano" (test: `scripts/test_split.ts`) |
| `src/cloud/groups.ts` · `src/groupShare.ts` | **Gruppi**: lista, proposte, "Lo prendo io", conti e pareggio; la parte per i gruppi nella mia spesa |
| `src/features.ts` | **Ruoli** (completo / partecipante) e funzioni bloccate; `components/LockedSheet` |
| `src/productIcons.ts` · `src/productEmoji.ts` · `src/foodShapes.ts` · `components/ProductIcon` | **Icone dei prodotti**: una per prodotto, stile confezione vera; prodotti scritti a mano per somiglianza, parole chiave o iniziale |
| `assets/food/` · `scripts/build_food_icons.ts` | Le immagini delle icone (Fluent Emoji di Microsoft, MIT, più confezioni nostre) e lo script che le prepara |
| `src/engine/` | Il **motore**: ottimizzazione, prezzi, negozi (`places.ts`), ricette (`kitchen.ts`), con test golden |
| `src/cloud/api.ts` | Collegamento a Supabase e OpenStreetMap |
| `src/components/` | Mappa (`TileMap`), loghi (`BrandLogo`), posizione (`LocationControl`, `AutoLocation`), notifiche (`PushSetup`, `NotifySettings`), aggiornamenti (`AppUpdates`), lista a card (`ShoppingList`), ricerca (`ProductSearch`), gruppi (`GroupList`, `GroupSheet`, `GroupAccounts`, `GroupReceipt`), inviti (`InviteHandler`, `FamilyInvites`), `HelpSheet`, `QtyStepper`, `DatePicker`, `ProfileSection` |
| `src/shopRules.ts` | Regole della spesa in corso (chi può smarcare, attese delle richieste) |
| `src/push.ts` | Registrazione del telefono per le notifiche |
| `src/store.tsx` | Preferenze e stato dell'app |
| `worker/index.js` | Il Worker Cloudflare (server aggiornamenti) |
| `scripts/ota-export.mjs` | Prepara i pacchetti di aggiornamento |
| `public/` | Loghi e `android-latest.json` |
| `plugins/withReleaseSigning.js` | Firma dell'APK |
| `app.json` · `wrangler.jsonc` | Configurazione app e Cloudflare |

## backend/

Il motore originale in Python (FastAPI). Serve per la **modalità locale** (`Avvia Mi Conviene.cmd`) e come riferimento: i test golden verificano che il motore dell'app dia gli stessi risultati.

## supabase/

`schema.sql` più le patch numerate (`patch_001` … `patch_019`), le prove SQL in `tests/` e le funzioni `functions/collega` e `functions/notifica`. Vedi [Database](Database).
