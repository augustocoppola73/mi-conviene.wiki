# Aggiornamenti e APK

Ci sono due tipi di aggiornamento.

```mermaid
flowchart TD
  C["Modifica al codice"] --> Q{"Cambia la parte<br/>nativa?<br/><i>permessi, notifiche,<br/>librerie native, icona</i>"}
  Q -->|"No · quasi sempre"| OTA["git push su GitHub"]
  OTA --> CF["Cloudflare ricostruisce<br/>(~3 minuti)"]
  CF --> APP["L'app scarica in sottofondo<br/>banner <b>Riavvia</b>"]
  Q -->|"Sì · raramente"| B["build.bat sul PC<br/>nuovo APK firmato"]
  B --> R["APK sul ramo <code>apk</code><br/>+ <code>android-latest.json</code>"]
  R --> BAN["Nell'app: banner<br/><b>Nuova versione · Scarica</b>"]

  classDef ok fill:#E3ECDF,stroke:#4F6B4A,color:#1D261C
  classDef rare fill:#F5E9DC,stroke:#8A5A2B,color:#3A240F
  class OTA,CF,APP ok
  class B,R,BAN rare
```

## Aggiornamento automatico (OTA)

- Protocollo `expo-updates`, servito dal Worker Cloudflare su `/api/ota/manifest`.
- L'app controlla al massimo ogni 2 minuti; quando l'aggiornamento è pronto mostra **Riavvia**.
- Gli aggiornamenti valgono solo per gli APK con lo stesso **`runtimeVersion`** (oggi `"2"`, in `frontend/app.json`). Quando si cambia la parte nativa si alza il numero e serve un APK nuovo.
- **Emergenza**: in `frontend/wrangler.jsonc` mettere `"OTA_MODE": "rollback"` → le app tornano alla versione dentro l'APK.

## Nuovo APK

Si costruisce sul PC di Augusto (niente servizi a pagamento):

1. Alzare `version` e `versionCode` in `frontend/app.json` (e `runtimeVersion` se serve).
2. Fare il commit di `package.json` **prima** della build.
3. `npx expo prebuild -p android --clean --no-install`, poi `%LOCALAPPDATA%\mc-build\build.bat` (JDK 21, Android SDK, solo arm64).
4. L'APK è firmato con la chiave in `%LOCALAPPDATA%\mc-build\firma`.
5. Caricare l'APK sul ramo `apk` e aggiornare `frontend/public/android-latest.json`.

Versione attuale: **1.2.0** (versionCode 5).

> Se la firma cambia, Android non accetta l'aggiornamento: bisogna disinstallare e reinstallare. Per questo la chiave di firma non va mai persa.
