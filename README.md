# Impasto - webapp

Calcolatore delle quantità di un impasto: scegli la ricetta, il peso del panetto e quanti panetti,
ottieni i grammi di ogni ingrediente. Sostituisce la versione desktop Python/exe.

Due soli file: `index.html` (tutto dentro, nessuna libreria esterna) e `ricette.json`.

## Come funziona il calcolo

Non esiste un ingrediente "principale". Si usa un fattore di scala unico:

```
fattore   = (numero_panetti x peso_panetto x (1 + sfrido)) / somma_dei_grammi_di_riferimento
quantità  = grammi_di_riferimento x fattore
```

I rapporti fra gli ingredienti restano quindi costanti per costruzione, e una ricetta può avere
un numero qualsiasi di ingredienti senza modificare il codice.

Arrotondamento in sola visualizzazione: da 100 g in su nessun decimale, fra 10 e 100 g un decimale,
sotto 10 g due decimali. La somma dei valori mostrati può differire di circa 1 g dal totale.
Qualsiasi ingrediente sotto 1 g viene segnalato perché non è pesabile con una bilancia da 1 g.

## Pubblicazione su GitHub Pages

1. Crea un repository, per esempio `impasto`.
2. Carica `index.html` e `ricette.json` nella radice del repository.
3. Settings > Pages > Source: `Deploy from a branch`, branch `main`, cartella `/ (root)`.
4. Dopo un minuto l'app è su `https://<tuo-utente>.github.io/impasto/`.

Il link funziona per chiunque, senza account. Nota: con GitHub Pages gratuito su account personale
il repository è pubblico, quindi app e ricette sono visibili a chi trova l'URL. Il tag `noindex`
nella pagina tiene fuori i motori di ricerca, ma è riservatezza per oscurità, non protezione.

Su iPhone: apri il link in Safari, Condividi > Aggiungi a Home. Si comporta come una app.

## Aggiungere una ricetta

Nell'app, pulsante **Nuova ricetta**. Inserisci nome e ingredienti in grammi di una infornata che
hai già fatto: contano solo i rapporti, non il totale. Poi:

- **Salva su questo dispositivo** la rende subito utilizzabile, ma solo sul tuo browser.
- **Copia JSON** ti mette negli appunti il blocco pronto. Incollalo dentro l'elenco `"ricette"` di
  `ricette.json` su GitHub (si fa dal browser, anche da telefono) per renderla visibile a tutti.

Le ricette salvate solo sul dispositivo sono marcate nella tendina e si possono eliminare.
Si perdono se svuoti i dati del browser.

Struttura di una ricetta:

```json
{
  "id": "identificativo-univoco",
  "nome": "Nome mostrato nella tendina",
  "note": "testo libero sotto il nome, facoltativo",
  "pesoPanettoDefault": 250,
  "panettiDefault": 4,
  "ingredienti": [
    { "nome": "Farina", "g": 620 },
    { "nome": "Acqua", "g": 400 }
  ]
}
```

## Prova in locale

Aprire `index.html` con doppio clic funziona, ma il browser blocca la lettura di `ricette.json`:
in quel caso l'app usa la copia di riserva scritta dentro `index.html`, quindi vedi solo la ricetta
napoletana. Per provare le ricette del file serve un server locale:

```powershell
cd "c:\Users\alessandro.fabbri\Desktop\claude workspace\pizza\webapp"
& "C:\Users\alessandro.fabbri\AppData\Local\anaconda3\envs\spyder-env\python.exe" -m http.server 8765
```

Poi apri `http://127.0.0.1:8765/`.

Se modifichi `ricette.json` su GitHub e non vedi la ricetta nuova, ricarica forzando
l'aggiornamento della cache.
