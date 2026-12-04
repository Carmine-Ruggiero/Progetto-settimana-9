# Cinesaga (React, class component)

Pagina TV Shows con righe di locandine per saga (OMDb). Cliccando una locandina si apre
una modale con le recensioni del film (API commenti di Strive): elenco, nuova recensione, eliminazione.

## Avvio
1. `npm install`
2. Nel file `.env` imposta `VITE_OMDB_KEY` (omdbapi.com/apikey.aspx) e `VITE_STRIVE_TOKEN` (il token dato da Strive)
3. `npm run dev` (dopo ogni modifica al `.env` riavvia Vite)
