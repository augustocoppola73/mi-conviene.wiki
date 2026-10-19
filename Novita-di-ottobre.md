# Novità di ottobre (8 → 20 ottobre 2026)

Cosa è cambiato da quando la wiki descriveva l'app all'8 ottobre. Le issue sono su GitHub.

## Spesa
- **Chi fa la spesa** si prende in modo esplicito; gli altri **chiedono** e chi la fa risponde (15 minuti) · #11
- **Spesa in due negozi** (al massimo 2) con **regole per reparto** ("📌 Sempre qui") · #2
- **Ti do una mano**: un familiare prende una parte della spesa in un altro negozio vicino a lui · #4
- **Scegli tu il negozio** nei Risultati ("Faccio la spesa qui" su ogni alternativa; "Sei da Lidl: fai la spesa qui?" se sei già dentro), con quanto costa in più · #25
- **Più supermercati preferiti**; a piedi o in bici niente negozi lontani (1,2 / 5 km); "in auto risparmieresti X, carburante compreso" · #19

## Lista
- **Card compatte** (fino a 4 per riga) divise per reparto, nell'ordine in cui giri nel tuo preferito; anche nella **spesa in corso**: un tocco e il prodotto va nel carrello · #24
- **Ordine dei reparti** imparato in modo robusto: un prodotto dimenticato e ripreso dopo non sposta il reparto · #24
- **Icone dei prodotti** stile confezione vera (scatoletta di tonno, vasetto di maionese, busta dei surgelati, vaschetta di macinato…); disegni Fluent Emoji (MIT) più confezioni nostre · #28 #29
- **Prodotti scritti a mano**: reparto modificabile; prezzo segnato in negozio e ricordato per negozio; nel catalogo di **tutti** (filtro sui nomi); prezzi fuori dal confronto tra negozi; nel Salvadanaio contano nel previsto · #26 #27

## Gruppi
- Feste, cene, coinquilini: inviti con scadenza, lista condivisa in tempo reale, "Lo prendo io", conti e pareggio, archivio; **modalità partecipante** per gli invitati · #12–#17 #21 #23 · vedi [Progetto Gruppi](Progetto-Gruppi)

## App
- Menu in basso: **Lista · Vicino a me · Salvadanaio (maialino) · Altro**; in Altro **Profilo** e **Volantini** (tolti dalla Lista) · #22
- **Profilo** a sezioni chiudibili; "Tu e account" in una sezione sola · #20
- Accesso: tolto il vecchio codice famiglia fisso; email solo col link (i modelli delle email di Supabase richiedono un servizio email proprio)
- Aggiornamenti: riga **Novità pronte · Ora**, applicazione al ritorno nell'app

## Database
Patch **006 → 019**: stato notifiche, richieste di spesa, tappe (due negozi, "Ti do una mano"), gruppi (struttura, inviti, gruppi evento, rientro, lista, spesa di famiglia con prodotti del gruppo, conti, archivio), prezzi dei prodotti scritti a mano, catalogo di tutti. Vedi [Database](Database).

---

# Seconda parte (15 → 20 ottobre 2026)

Due giri di **agenti tester** (UI/UX, spesa, gruppi, backend) hanno provato l'app intera: 50 issue (#52–#101), le priorità alte sono sistemate. Più alcune funzioni nuove.

## Funzioni nuove
- **Lista di casa** in diretta per la famiglia: una sola lista, si aggiorna da sola su tutti i telefoni, «aggiunto da Moira»; tolti Invia/Scarica lista · #91
- **Organizza la festa**: tipo di evento (grigliata, pizzata, compleanno, aperitivo, **rinfresco**, cena, colazione, pic-nic) + adulti e bambini → lista con le quantità; anche nella lista personale (✨ Festa) · #46 #67
- **Cassa comune** del gruppo: budget in tutto o a testa, speso/budget, a testa finora, stima di quanto costa la lista, avviso se uno scontrino fa sforare · #47
- **Chi porta cosa**: righe «🎒 da portare» con «Lo porto io» e valore facoltativo nei conti · #50
- **Riepilogo del mese** e **obiettivo di risparmio** di famiglia nel Salvadanaio · #38 #39
- **Modalità negozio** a tutto schermo, **promemoria** «Di solito lo ricompri», condividi la lista come testo · #41 #35 #44 #42
- **Preferenze sul profilo online**: nome, preferiti, budget… tornano su ogni telefono · #75

## Sicurezza e privacy (patch 022)
- Spese e ricette solo nella **propria** famiglia; chi le ha create non si cambia · #52
- **Prezzi visti**: date e offerte riportate nei limiti, prezzi fuori scala scartati (oltre 4 volte Open Prices), 4 righe a persona, utenti senza account esclusi; chi ha visto un prezzo non è più leggibile · #53 #54
- La lista del gruppo non è cancellabile dai membri · #55
- **Rientro** «Sono Luca» solo con l'ok del proprietario (nessuno si conferma da solo) · #58

## Conti e spesa (patch 023, 026)
- **Pareggi**: «Ho dato» da confermare, «Ricevuto»/«Confermo» da chi riceve, mai più del debito, annullabili; quote al centesimo (la somma fa sempre 0); chi esce resta nei conti · #56 #57
- La spesa si chiude **una volta sola** e solo da chi la fa (non da chi aiuta); scontrini del gruppo senza doppioni, pagati da chi ha fatto la spesa · #59 #60
- Spunte senza rete rifiutate: scartate con avviso; «Spesa finita» resta dopo un ricaricamento · #61 #62
- **Risparmio ricalcolato a fine spesa** sui prodotti presi davvero · #63
- Conferme e Annulla sulle azioni che cancellano; «Svuota» con Annulla · #64
- Risultati: ricalcolo se la lista è cambiata, alternative in ordine di prezzo, posizione chiesta prima del confronto · #66 #68 #69
- Ricerca: con Invio il prodotto base (latte → Latte intero); importi all'italiana (1.234,50); errori spiegati · #72 #81 #71
- Nomi: mai la parte dell'email, si chiede «Come ti chiami?» all'invito · #74

## Database
Patch **020 → 026**: obiettivo di risparmio, cassa comune e «da portare», sicurezza, conti e spesa, obiettivo di famiglia, **lista di casa** (`home_list_items`) e preferenze online, correzioni del secondo giro. Vedi [Database](Database).
