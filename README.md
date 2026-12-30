# Integratori — web app per iPhone

Web app locale per ricordare integratori con dose, quantità, giorni, orari, scorta e storico.

## Dati

- Integratori e storico sono salvati nel browser dell'iPhone (`localStorage`).
- La foto dell'etichetta viene letta nel browser. La prima lettura OCR scarica il motore Tesseract.js e i dati lingua da una CDN; la foto non viene inviata a un server.
- In alternativa puoi copiare il testo dalla foto con Live Text di iOS e incollarlo nella scheda.
- Esporta ogni tanto il backup JSON dalla sezione **Altro**.

## Installazione

Una web app installabile e offline deve essere aperta tramite **HTTPS**. Puoi pubblicare questa cartella su un hosting statico HTTPS a tua scelta, per esempio GitHub Pages o Netlify Drop. L'hosting serve solo i file dell'app: i tuoi dati restano nel browser dell'iPhone.

Poi, su iPhone:

1. Apri l'indirizzo HTTPS in Safari.
2. Tocca **Condividi**.
3. Tocca **Aggiungi alla schermata Home**.
4. Apri **Integratori** dalla nuova icona.

Se apri `index.html` come file locale, alcune funzioni del browser possono non essere disponibili e i dati potrebbero non persistere come in una web app installata.

## Notifiche

iOS non permette a una web app locale di programmare notifiche affidabili a web app chiusa senza un server push. Perciò la web app include:

- avviso quando è aperta all'orario previsto;
- esportazione **Promemoria Calendario** (`.ics`) con eventi ricorrenti e avviso all'orario scelto.

Importa il file `.ics` nel Calendario iPhone per ricevere gli avvisi anche con la web app chiusa. Dopo modifiche a giorni/orari, esporta e importa di nuovo il file, rimuovendo i vecchi eventi per evitare doppioni.

## Funzioni

- Più integratori, giorni e orari.
- Dose e unità a ogni assunzione.
- Preso/saltato e storico.
- Scorta facoltativa.
- Foto etichetta + OCR/proposta dati da verificare.
- Backup/importazione JSON.
- Promemoria ricorrenti per Calendario.
