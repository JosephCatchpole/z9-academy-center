# Z9 Academy Center · sito web

Sito statico (un file `index.html` + cartella `img/`) per Z9 Academy Center, Via Lucera km 3,2, Foggia.

Sezioni: Home, Scuola calcio, Tornei, Prenota un campo, La struttura, Prenota la tua festa, Contatti.
Le prenotazioni e i moduli inviano un messaggio precompilato su WhatsApp.

## Pubblicazione
- **Netlify / Vercel:** importa il repository, nessun comando di build, cartella di pubblicazione `/`.
- **GitHub Pages:** Settings → Pages → Deploy from branch `main`, cartella `/` (richiede repo pubblico o piano a pagamento).

## Da completare
Vedi [INFO-MANCANTI.md](INFO-MANCANTI.md): prezzi, orari, pacchetti festa, testi privacy e **liberatorie per le foto con minori**.

## Area gestore (demo)
Tocca 3 volte il logo Z9 (o tienilo premuto 1,5 s) per aprire il login: utente `admin`, password `admin`.
È una demo con dati di esempio salvati nel browser (`gestionale.html`): il login è solo lato client e **non protegge nulla**. Prima di usarla davvero serve un backend con autenticazione.
- `iscrizione.html`: modulo di iscrizione squadra ai tornei (si apre dal pulsante nella sezione Tornei).
- `tabellone.html`: tabellone dei tornei con classifica, formazioni sul campetto, marcatori e fase finale (dati di esempio).
