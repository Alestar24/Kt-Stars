# Pichu KT — versione tua, offline / GitHub Pages

Questa cartella contiene una PWA statica: nessun backend, nessun database remoto e nessuna dipendenza da un server applicativo.

## Opzione 1: usarla offline senza hosting

Apri `index.html` direttamente nel browser. L'app contiene già squadre, editor, roster builder e tracker.

Nota: alcuni browser limitano il salvataggio locale dei file aperti da `file://`. Per un uso stabile su telefono è preferibile installarla da GitHub Pages oppure da un server locale.

## Opzione 2: pubblicarla su GitHub Pages

1. Crea un nuovo repository su GitHub, per esempio `pichu-kt`.
2. Carica nella root del repository tutti i file di questa cartella:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon.svg`
   - `README.md` (facoltativo)
3. Nel repository apri **Settings → Pages**.
4. In **Build and deployment**, scegli **Deploy from a branch**.
5. Seleziona il branch `main` e la cartella `/ (root)`, poi salva.
6. Dopo qualche minuto GitHub mostrerà l'indirizzo pubblico, simile a:
   `https://TUO-USERNAME.github.io/pichu-kt/`
7. Apri quell'indirizzo su Android con Chrome e usa **Installa Pichu KT** oppure **Aggiungi a schermata Home**.

Dopo la prima apertura online, il service worker salva l'app nella cache: potrà essere aperta dalla Home anche offline.

## Dati e backup

Squadre personali, roster e partite sono salvati localmente nel browser del dispositivo, non su GitHub. Se cambi telefono, browser o indirizzo del sito, esporta prima il backup JSON dall'app e importalo nella nuova installazione.

## Aggiornamenti

Per aggiornare l'app, sostituisci i file nel repository. Se modifichi `index.html`, cambia anche il nome della cache in `sw.js` (per esempio da `pichu-kt-v1` a `pichu-kt-v2`) per forzare l'aggiornamento sui dispositivi già installati.

## Contenuti

- 51 kill team ufficiali e 5 squadre speciali/NPO precaricate
- editor per squadre homebrew
- roster builder
- tracker di partita
- import/export JSON
- funzionamento offline dopo la prima apertura da HTTPS
