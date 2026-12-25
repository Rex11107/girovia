# Girovia su Android (emulatore): prova offline

Eseguito: 2026-12-25T12:21:34.217Z

Android API 34 · WebView com.google.android.webview, 113.0.5672.136

## 1. Online
- ❌ L'app si apre — locator.waitFor: Timeout 30000ms exceeded.
- ✅ Gira come app Android con il componente Rete
- ❌ La mappa si carica — page.waitForFunction: Timeout 45000ms exceeded.
- ❌ Partenze dalla stazione SMN — page.click: Timeout 30000ms exceeded.
- ❌ Percorso con i mezzi verso Pontassieve — page.click: Timeout 30000ms exceeded.
- ❌ Viaggio salvato — page.click: Timeout 30000ms exceeded.
- ❌ Dettaglio e corsa intera — locator.click: Timeout 30000ms exceeded.
- ✅ Tile della mappa conservate sul telefono — 8 riquadri

## 2. Modalità aereo con l'app aperta
- ❌ Compare l'avviso "Sei offline" — locator.waitFor: Timeout 15000ms exceeded.

## 3. App riaperta senza rete
- ✅ L'app si apre offline — Dove vuoi andare?
- ✅ Avviso offline all'avvio
- ✅ La mappa mostra le zone già viste — 8 riquadri dalla memoria
- ❌ Viaggio salvato → risultati salvati — locator.click: Timeout 30000ms exceeded.
- ❌ Corsa intera salvata — locator.click: Timeout 30000ms exceeded.
- ❌ Partenze salvate della stazione SMN — page.click: Timeout 30000ms exceeded.
- ✅ Ricerca nuova offline: messaggio chiaro, nessun blocco — Sei offline: puoi riaprire i viaggi e le fermate già consultati, il resto torna con la ret

## 4. Di nuovo online
- ✅ L'avviso offline sparisce
- ✅ La ricerca torna a funzionare — 5 soluzioni Fiesole → Pontassieve

**Esito: 10 verifiche fallite**
