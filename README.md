# pronostici-notifiche

La paginetta che attiva le notifiche sul telefono per il gioco dei pronostici della Serie A tra amici.
Si apre dal sito dei pronostici (campanella → «Attiva notifiche»). Non si apre da sola: le serve il link personale.

- `index.html`: la paginetta (versione 7). In fondo alla pagina c'è scritta la versione.
- `OneSignalSDKWorker.js`: serve a OneSignal per mandare le notifiche.
- `manifest.json` e le icone (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`): per aggiungerla alla schermata Home (su iPhone le notifiche arrivano solo così).

Dalla versione 7 è un'icona sola, «Pronostici»: aperta dalla schermata Home con il sito su Google, mostra il gioco a tutto schermo, già entrato, e le notifiche si attivano da un riquadro che sale da sotto. Le icone «Notifiche» messe con le versioni prima aprono anche loro il gioco.
Con il sito acceso su un computer (Tailscale, Cloudflare, DuckDNS) funziona come la 6: solo le notifiche.
Dopo un trasloco passa da sola al nuovo indirizzo. Se il sito è spento, lo dice e mostra comunque se le notifiche sono attive.
