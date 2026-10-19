# Mi Conviene · come è fatta

> "Non devi spendere meno a tutti i costi. Devi spendere meglio."

Scrivi la lista della spesa e l'app ti dice **dove conviene andare**, contando prezzo, viaggio, carburante e tempo. I calcoli si fanno **sul telefono**. Online ci sono solo i dati condivisi della famiglia, i prezzi e pochi servizi di supporto, tutti su piani gratuiti.

## Lo schema

```mermaid
flowchart TB
  subgraph TEL["📱 Telefono (tu e Moira)"]
    direction LR
    APP["<b>App Mi Conviene</b><br/>APK Android o browser<br/>motore di calcolo interno"]
    GMAPS["Google Maps<br/><i>Portami lì</i>"]
    GPS["GPS"]
  end

  subgraph NOSTRI["☁️ Servizi nostri · gratis"]
    direction LR
    SB["<b>Supabase</b><br/>database · accesso<br/>funzioni collega e notifica"]
    CF["<b>Cloudflare</b><br/>versione web<br/>aggiornamenti automatici<br/>loghi"]
    GH["<b>GitHub</b><br/>codice · APK<br/>robot notturno prezzi"]
    FB["<b>Firebase</b><br/>consegna notifiche"]
  end

  subgraph FONTI["🌍 Dati pubblici"]
    direction LR
    OSM["<b>OpenStreetMap</b><br/>negozi · parcheggi<br/>indirizzi · mappa"]
    MIMIT["<b>MIMIT</b><br/>prezzi carburanti"]
    OP["<b>Open Prices</b><br/>prezzi prodotti"]
  end

  PC["💻 <b>PC di Augusto</b><br/>codice · costruzione APK<br/>chiave di firma"]

  APP <-->|"famiglia, liste,<br/>spese, prezzi"| SB
  APP -->|"aggiornamenti,<br/>loghi"| CF
  APP -->|"scarica APK"| GH
  APP -->|"negozi vicini,<br/>mappa"| OSM
  APP --> GMAPS
  GPS --> APP
  SB -->|"notifica"| FB
  FB -->|"push"| APP
  GH -->|"ogni notte"| SB
  MIMIT --> GH
  OP --> GH
  PC -->|"git push"| GH
  GH -->|"a ogni modifica"| CF

  classDef tel fill:#E3ECDF,stroke:#4F6B4A,color:#1D261C
  classDef ours fill:#E1EBF5,stroke:#2F5D8A,color:#13283D
  classDef data fill:#F5E9DC,stroke:#8A5A2B,color:#3A240F
  classDef pc fill:#ECE7F5,stroke:#6B5B8C,color:#2A2140
  class APP,GMAPS,GPS tel
  class SB,CF,GH,FB ours
  class OSM,MIMIT,OP data
  class PC pc
  style TEL fill:#F4F8F2,stroke:#4F6B4A,stroke-width:2px
  style NOSTRI fill:#F2F6FB,stroke:#2F5D8A,stroke-width:2px
  style FONTI fill:#FBF6F0,stroke:#8A5A2B,stroke-width:2px
```

## Le pagine

| Pagina | Cosa trovi |
|---|---|
| [Servizi](Servizi) | Ogni servizio esterno: cosa fa, dove si configura, quanto costa |
| [Database](Database) | Le tabelle di Supabase: come sono collegate, a cosa servono, chi le vede, la pulizia automatica |
| [Percorsi](Percorsi) | Cosa succede passo per passo: spesa migliore, notifiche, accesso |
| [Progetto Gruppi](Progetto-Gruppi) | Feste, cene, coinquilini: liste condivise, "Lo prendo io", conti e modalità partecipante |
| [Novità di ottobre](Novita-di-ottobre) | Cosa è cambiato dall'8 al 20 ottobre 2026 (con la sessione dei tester) |
| [Aggiornamenti e APK](Aggiornamenti-e-APK) | Come arriva una modifica sui telefoni, come si costruisce l'APK |
| [Codice](Codice) | Le cartelle del repository e i file principali |
| [Chiavi e segreti](Chiavi-e-segreti) | Dove stanno le chiavi, cosa non va mai su GitHub |

## In breve

- **App**: Expo / React Native, una sola base di codice per Android e web. Menu in basso: **Lista · Vicino a me · Salvadanaio · Altro** (Profilo e Volantini stanno in Altro). In famiglia la Lista è la **lista di casa**, in comune e in diretta.
- **Motore**: TypeScript dentro l'app (`frontend/src/engine`), verificato con test "golden" contro il motore Python originale (`backend`).
- **Indirizzo web**: https://mi-conviene.augustocoppola.workers.dev
- **APK**: https://raw.githubusercontent.com/augustocoppola73/mi-conviene/apk/MiConviene.apk
- **Documentazione tecnica completa**: [`docs/DOCUMENTAZIONE.md`](https://github.com/augustocoppola73/mi-conviene/blob/main/docs/DOCUMENTAZIONE.md)
