# pronostici-notifiche

La paginetta che attiva le notifiche sul telefono per il gioco dei pronostici della Serie A tra amici.
Si apre dal sito dei pronostici (campanella → «Attiva notifiche»). Non si apre da sola: le serve il link personale.

- `index.html`: la paginetta (versione 6). In fondo alla pagina c'è scritta la versione.
- `OneSignalSDKWorker.js`: serve a OneSignal per mandare le notifiche.
- `manifest.json` e le icone: per aggiungerla alla schermata Home (su iPhone le notifiche arrivano solo così).

La versione 6 ha lo stesso aspetto dell'app (colori e scritte); per il resto è uguale alla 5, che funziona sia con il sito su Google sia con il sito acceso su un computer (Tailscale, Cloudflare, DuckDNS).
Dopo un trasloco passa da sola al nuovo indirizzo. Se il sito è spento, lo dice e mostra comunque se le notifiche sono attive.
