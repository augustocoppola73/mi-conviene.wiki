# Chiavi e segreti

> Il repository è **pubblico**: nessuna chiave va mai su GitHub, né nei file né nelle chat.

```mermaid
flowchart LR
  subgraph PC["💻 PC"]
    K["Chiave di firma APK<br/><code>mc-build\firma</code>"]
    T["Token Cloudflare e Supabase<br/>variabili di Windows"]
    G["google-services.json<br/><code>frontend/</code>, fuori da git"]
  end
  subgraph SB["Supabase"]
    FCM["FCM_SERVICE_ACCOUNT<br/>secret delle funzioni"]
    NS["notify_secret<br/>tabella app_secrets"]
  end
  subgraph GH["GitHub"]
    SK["SUPABASE_URL<br/>SUPABASE_SECRET_KEY<br/>secrets di Actions"]
  end
  K -->|firma| APK["APK"]
  G -->|dentro| APK
  T -->|pubblicare, leggere errori| CF["Cloudflare / Supabase"]
  FCM -->|"invia notifiche"| F["Firebase"]
  SK -->|"robot notturno"| DB[("Database")]
  style PC fill:#ECE7F5,stroke:#6B5B8C
  style SB fill:#E1EBF5,stroke:#2F5D8A
  style GH fill:#F4F8F2,stroke:#4F6B4A
```

| Cosa | A cosa serve | Dove sta |
|---|---|---|
| **Chiave di firma** | Firmare gli APK (servirà anche per il Play Store). **Se si perde, l'app non si può più aggiornare.** | `%LOCALAPPDATA%\mc-build\firma` · tenerne una copia di sicurezza |
| **FCM_SERVICE_ACCOUNT** | La funzione `notifica` invia tramite Firebase | Supabase › Edge Functions › Secrets |
| **notify_secret** | Solo il database può chiamare `notifica` | Tabella `app_secrets` (non leggibile dall'app) |
| **SUPABASE_SECRET_KEY** | Il robot notturno scrive i prezzi | GitHub › Settings › Secrets › Actions |
| **CLOUDFLARE_API_TOKEN**, **SUPABASE_ACCESS_TOKEN** | Pubblicare e controllare dal PC | Variabili d'ambiente di Windows |
| **google-services.json** | Collega l'APK al progetto Firebase (non è segreto) | `frontend/` sul PC, escluso da git |

Le **foto degli scontrini** non vengono mai salvate.
