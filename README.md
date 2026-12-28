# grafici-snapshot

Dati di mercato pubblici di 11 criptovalute, pubblicati in automatico due volte al giorno (06:30 e 18:30, Europe/Rome).
Il file da leggere è **`latest.json`**. Se supera 5 MB diventa `latest.json.gz` (gzip) e `latest.json` viene tolto.

Contiene solo dati di mercato e codici degli avvisi. Nessuna chiave, nessuna posizione aperta. Non è consulenza finanziaria.

## Come leggerlo

```python
import json, urllib.request
d = json.load(urllib.request.urlopen("https://raw.githubusercontent.com/<utente>/grafici-snapshot/main/latest.json"))
col = d["colonne"]["candele"]
ultima = dict(zip(col, d["coin"]["TAO"]["candele"]["4h"][-1]))
```

Controlla sempre `generato_il`: se è più vecchio di 13 ore, la pubblicazione è ferma.

## Campi principali

| Campo | Significato |
|---|---|
| `generato_il` | Data e ora di generazione, ISO 8601, Europe/Rome |
| `versione_schema` | `1` |
| `colonne` | Ordine delle colonne nelle righe delle serie |
| `avvisi_attivi`, `avvisi_scattati`, `avvisi_scaduti` | Vedi "Avvisi" |
| `coin` | Un oggetto per ogni coin: BTC, ETH, HYPE, TAO, ZEC, UNI, SOL, LTC, ENA, INJ, NEAR |

## Campi di ogni coin

Coppia: futures perpetui USDT. Un valore `null` vuol dire dato non disponibile, mai zero.

| Campo | Significato |
|---|---|
| `errore` | `null` se è tutto a posto, altrimenti quali dati mancano |
| `prezzo` | Ultimo prezzo Bitget al momento della generazione, in USDT |
| `livelli` | Apertura di giorno, settimana (lunedì) e mese in corso; massimo e minimo del giorno e della settimana precedenti. Confini in UTC, prezzi Bitget |
| `candele` | Serie `1W` (200), `1D` (400), `12h` (200), `4h` (300), `1h` (300). Meno righe se la coin è quotata da poco |
| `open_interest` | Serie `1D`, `12h`, `4h`, `1h` |
| `funding` | `attuale_pct`, `prossimo_pagamento` (UTC), `serie_7g` |

### Candele

Solo candele **chiuse**, dalla più vecchia alla più recente. Ogni riga è una lista:

| Colonna | Unità |
|---|---|
| `time` | Apertura della candela, UTC |
| `open`, `high`, `low`, `close` | USDT, prezzi Bitget |
| `volume` | Binance + Bitget, in moneta base. `null` se manca Binance |
| `volume_binance`, `volume_bitget` | Moneta base |
| `delta_binance` | Moneta base. Delta reale: `2 * volume comprato a mercato - volume` |

### Open Interest

Solo Binance Futures. `time` è l'apertura della candela, il valore è quello **alla chiusura** della stessa candela.
`oi` è in moneta base, `oi_usd` in dollari. L'archivio parte da 30 giorni prima dell'installazione e cresce nel tempo.

### Funding

Solo Binance. Valori in **percento** per periodo di pagamento: `0.01` vuol dire 0,01%.
Positivo: i long pagano gli short.

## Avvisi

- `avvisi_attivi`: in attesa. `problema`, se presente, segnala una candela non controllata per dati mancanti.
- `avvisi_scattati`: scattati dopo la pubblicazione precedente, con `scattato_il`, `prezzo`, `candela_utc`, `delta_binance`, `oi`, `oi_variazione_pct`, `funding_pct`.
- `avvisi_scaduti`: scaduti senza scattare dopo la pubblicazione precedente.

### Sintassi

Una riga per avviso:

```
COIN | timeframe | condizione & condizione | scade AAAA-MM-GG | nota
TAO | 4h | chiusura_sotto 180 & delta<0 | scade 2027-01-02 | P1 short retest POC
```

Timeframe: `1h`, `4h`, `12h`, `1D`. Le condizioni unite da `&` devono essere vere insieme, sulla stessa candela.
Numeri senza punto delle migliaia: `85000`, `0.1225`.

| Condizione | Vera quando |
|---|---|
| `tocco X` | Il prezzo tocca X. Da sola è controllata ogni minuto; insieme ad altre, alla chiusura della candela |
| `chiusura_sopra X` / `chiusura_sotto X` | La candela chiude sopra / sotto X, anche se lo era già prima |
| `rientro_sopra X` | Il minimo è sotto X e la chiusura è sopra (falso breakdown) |
| `rientro_sotto X` | Il massimo è sopra X e la chiusura è sotto (falso breakout) |
| `delta>0` / `delta<0` | Segno del delta Binance della candela |
| `oi>+N%` / `oi<-N%` | Variazione dell'Open Interest Binance tra apertura e chiusura della candela |
| `funding>N` / `funding<N` | Tasso Binance attuale, in percento: `funding>0.01` vuol dire più di 0,01% |

I prezzi delle condizioni sono quelli dei futures Bitget. Ogni avviso scatta una volta sola.
È valido fino alle 23:59 (Europe/Rome) del giorno di scadenza.
