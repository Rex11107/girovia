# Girovia su Android (emulatore): prova offline

Eseguito: 2026-12-04T06:02:53.944Z

Android API 34 · WebView com.google.android.webview, 113.0.5672.136

## 1. Online
- ✅ L'app si apre — Dove vuoi andare?
- ✅ Gira come app Android con il componente Rete
- ✅ La mappa si carica — 8 riquadri
- ✅ Partenze dalla stazione SMN — 25 partenze
- ✅ Percorso con i mezzi verso Pontassieve — 5 soluzioni
- ✅ Viaggio salvato
- ✅ Dettaglio e corsa intera — 10 fermate
- ✅ Tile della mappa conservate sul telefono — 46 riquadri

## 2. Modalità aereo con l'app aperta
- ✅ Compare l'avviso "Sei offline" — Sei offline · mappa, viaggi e fermate già visti restano disponibili

## 3. App riaperta senza rete
- ✅ L'app si apre offline — Dove vuoi andare?
- ✅ Avviso offline all'avvio
- ✅ La mappa mostra le zone già viste — 8 riquadri dalla memoria
- ❌ Viaggio salvato → risultati salvati — page.click: Target page, context or browser has been closed
- ❌ Corsa intera salvata — locator.click: Target page, context or browser has been closed
- ❌ Partenze salvate della stazione SMN — page.click: Target page, context or browser has been closed
- ❌ Ricerca nuova offline: messaggio chiaro, nessun blocco — page.click: Target page, context or browser has been closed

## 4. Di nuovo online
- ❌ L'avviso offline sparisce — locator.waitFor: Target page, context or browser has been closed
- ❌ La ricerca torna a funzionare — page.click: Target page, context or browser has been closed

**Esito: 6 verifiche fallite**
