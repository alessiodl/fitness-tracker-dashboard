# Fitness Tracker Dashboard

Dashboard statica single-file per il monitoraggio di peso corporeo, calorie/macro, allenamento (forza SBD) e recupero.

**Live:** https://alessiodl.github.io/fitness-tracker-dashboard/

## Funzionalità principali

- **Peso & Trend**: andamento pesate, media mobile, trend lineare e stato rispetto all'obiettivo.
- **Calorie & Macro**: monitoraggio dell'introito calorico e dei macronutrienti.
- **Allenamento & Forza**: analisi delle alzate principali (Squat, Panca piana, Stacco da terra), e1RM e volume.
- **Recupero**: indicatori dedicati al recupero.
- **Tema Chiaro / Scuro** e filtri temporali salvati localmente nel browser.

## Stack tecnico

Applicazione client-side senza build step (`index.html`):

- [Vue 3](https://vuejs.org/) (CDN global prod build)
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [Apache ECharts](https://echarts.apache.org/)
- Google Fonts (`Inter`)

## Configurazione dati

La dashboard legge i dati da endpoint Google Apps Script tramite un `API_TOKEN` salvato esclusivamente nel `localStorage` del browser (inseribile direttamente dall'interfaccia). In assenza di token o connessione, utilizza dati di esempio integrati.

## Uso in locale

Apri `index.html` direttamente nel browser oppure servilo con qualsiasi server statico.
