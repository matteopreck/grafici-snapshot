# grafici-snapshot

Dati di mercato pubblici di 15 criptovalute, pubblicati in automatico.
Il file da leggere è **`latest.json`**, presente su due rami con lo stesso schema:

| Ramo | Quando | Storia |
|---|---|---|
| `main` | 06:30, 13:05, 17:05 e 21:05 (Europe/Rome), più le pubblicazioni manuali | Un commit per pubblicazione |
| `live` | Ogni ora al minuto 5, più le pubblicazioni manuali | Un solo commit, sostituito ogni volta: non fare `git pull`, clona di nuovo |

```
git clone -b live --depth 1 https://github.com/<utente>/grafici-snapshot
```

 Se supera 5 MB diventa `latest.json.gz` (gzip) e `latest.json` viene tolto.

Contiene solo dati di mercato e codici degli avvisi. Nessuna chiave, nessuna posizione aperta. Non è consulenza finanziaria.

## Come leggerlo

```python
import json, urllib.request
d = json.load(urllib.request.urlopen("https://raw.githubusercontent.com/<utente>/grafici-snapshot/main/latest.json"))
col = d["colonne"]["candele"]
ultima = dict(zip(col, d["coin"]["TAO"]["candele"]["4h"][-1]))
```

Per i dati più freschi sostituisci `main` con `live`.
Controlla sempre `generato_il`: su `live` non deve superare i 65 minuti, su `main` le 10 ore.

## Campi principali

| Campo | Significato |
|---|---|
| `generato_il` | Data e ora di generazione, ISO 8601, Europe/Rome |
| `versione_schema`, `versione_minore` | `1` e `3`. La minore cresce quando si aggiungono campi, senza cambiare quelli esistenti |
| `errore` | `null`, oppure cosa manca nei campi generali |
| `coin_principali` | Le 11 coin seguite da sempre |
| `colonne` | Ordine delle colonne nelle righe delle serie |
| `avvisi_attivi`, `avvisi_scattati`, `avvisi_scaduti`, `avvisi_scattati_48h`, `avvisi_prezzo` | Vedi "Avvisi" |
| `inserimento_auto` | Stato degli avvisi inseriti in automatico. Vedi "Inserimento automatico" |
| `mercato` | Dominance e capitalizzazione. Vedi "Mercato" |
| `coin` | Un oggetto per ogni coin: BTC, ETH, HYPE, TAO, ZEC, UNI, SOL, LTC, ENA, INJ, NEAR, BNB, AVAX, AAVE, ALGO |

## Campi di ogni coin

Coppia: futures perpetui USDT. Un valore `null` vuol dire dato non disponibile, mai zero.

| Campo | Significato |
|---|---|
| `errore` | `null` se è tutto a posto, altrimenti quali dati mancano |
| `prezzo` | Ultimo prezzo Bitget al momento della generazione, in USDT |
| `livelli` | Apertura di giorno, settimana (lunedì) e mese in corso; massimo e minimo del giorno e della settimana precedenti. Confini in UTC, prezzi Bitget |
| `candele` | Serie `1W` (200), `1D` (400), `12h` (200), `4h` (300), `1h` (300), `15m` (200). Meno righe se la coin è quotata da poco |
| `open_interest` | Serie `1D`, `12h`, `4h`, `1h` |
| `candele_in_corso` | La candela ancora aperta di `1h`, `4h`, `12h`, `1D`, stesse colonne di `candele`. `close` è l'ultimo prezzo, i volumi sono parziali |
| `funding` | `attuale_pct`, `prossimo_pagamento` (UTC), `serie_7g` |
| `long_short` | `attuale`, `24h_fa`, `serie_7g` a passo orario |
| `medie_fisse` | Medie calcolate sempre sul loro timeframe: `MM200_1G`, `MM50_1G` (semplici, giornaliere), `EMA21_1S` (esponenziale, settimanale), `MM50_1S` (semplice, settimanale). Per ognuna: `valore` (con il prezzo attuale come chiusura della candela in corso), `ultima_chiusura` (solo candele chiuse), `distanza_pct` (prezzo rispetto a `valore`). Candele Bitget: `mm200`, `mm50` del `cruscotto` usano Binance e possono differire di poco |
| `cruscotto` | Gli stessi risultati della pagina Cruscotto dell'app. Vedi sotto |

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

### Long/short

Rapporto tra numero di account long e short su Binance Futures (`globalLongShortAccountRatio`). `2` vuol dire due account long per ogni short.

### Cruscotto

Calcolato sulle candele **Binance** futures (Bitget solo se la coin non esiste su Binance), quindi i prezzi possono differire di poco da `candele`.

| Campo | Significato |
|---|---|
| `calcolato_il`, `fonte`, `prezzo` | Ora del calcolo (Europe/Rome), exchange, prezzo usato |
| `verdetto` | `long` con almeno 3 segnali long in più, `short` con almeno 3 short in più, altrimenti `neutro`. `null` con meno di 4 indicatori |
| `segnali_long`, `segnali_short`, `segnali_disponibili` | Conteggi sugli 8 indicatori |
| `indicatori` | Per ognuno: `stato` (`long`, `short`, `neutro`, `null`), `testo`, `valori` |
| `livelli` | `mm200`, `mm50`, `ema21` (daily), `massimo_7g`, `minimo_7g`, `vah_30g`, `poc_30g`, `val_30g` |

| Indicatore | `valori` |
|---|---|
| `trend_mm200` | `mm200`, `distanza_pct` |
| `medie_breve` | `ema21`, `mm50` |
| `struttura_4h` | `massimi` e `minimi` (ultimi due confermati, con `time` UTC), `rottura` (`rialzo`, `ribasso`, `null`), `rottura_confermata`, `livello_rotto`, `chiusure_oltre` |
| `profilo_30g` | `val`, `poc`, `vah` |
| `cvd_7g` | `prezzo_var_pct`, `delta_netto` e `delta_ultima_4h` (moneta base), `delta_pct_volume` |
| `open_interest_24h` | `oi` (moneta base), `oi_var_pct`, `prezzo_var_pct` |
| `funding` | `tasso_pct`, `intervallo_ore`, `equivalente_8h_pct` (usato per lo stato) |
| `long_short` | `attuale`, `24h_fa` |

**Struttura 4h.** Un massimo o minimo è confermato quando le 3 candele prima e le 3 dopo non lo superano. Si usano solo candele chiuse. `H` e `L` sono gli ultimi confermati, `c0` l'ultima chiusura, `c1` la precedente.

| Ordine | Condizione | Stato | Testo |
|---|---|---|---|
| 1 | `c0 > H` e `c1 > H` | `long` | Struttura rotta al rialzo |
| 2 | `c0 > H` e `c1 <= H` | `neutro` | Rottura al rialzo da confermare |
| 3 | `c0 < L` e `c1 < L` | `short` | Struttura rotta al ribasso |
| 4 | `c0 < L` e `c1 >= L` | `neutro` | Rottura al ribasso da confermare |
| 5 | nessuna | secondo gli ultimi due massimi e minimi | crescenti = `long`, decrescenti = `short`, misti = `neutro` |

## Mercato

`BTC.D`, `ETH.D`, `USDT.D` (percento), `TOTAL`, `TOTAL2`, `TOTAL3` (dollari), con `valore`, `var_24h_pct`, `var_7g_pct` (variazione relativa), `aggiornato_il`, `fonte`.
Al momento i valori sono `null`: la fonte è CoinGecko, che per ridistribuire i dati chiede una licenza apposita.

## Avvisi

- `avvisi_attivi`: in attesa. `problema`, se presente, segnala una candela non controllata per dati mancanti.
- `avvisi_scattati`: scattati dopo la pubblicazione precedente **di `main`**, con `scattato_il`, `prezzo`, `candela_utc`, `delta_binance`, `oi`, `oi_variazione_pct`, `funding_pct`.
- `avvisi_scaduti`: scaduti senza scattare dopo la pubblicazione precedente di `main`.
- `avvisi_scattati_48h`: tutti quelli scattati nelle ultime 48 ore, stessi campi.
- `avvisi_prezzo`: livelli manuali in attesa: `coin`, `prezzo`, `creato_il` (`null` se creati prima che la data venisse registrata).

Ogni avviso ha `origine`: `auto` (inserito dall'analisi automatica, con il suo `id`) oppure `manuale`.

### Inserimento automatico

`inserimento_auto` riguarda l'ultimo file di codici elaborato dal server:

| Campo | Significato |
|---|---|
| `attivo` | Se l'inserimento automatico è acceso |
| `ultimo_file` | Analisi elaborata per ultima, `AAAA-MM-GG_HHMM`. `null` se nessuna |
| `elaborato_il` | Data e ora, Europe/Rome |
| `inseriti`, `tolti` | `id` degli avvisi |
| `scartati` | `id` e `motivo`: `file_non_valido`, `file_vecchio`, `codice_non_valido`, `scadenza`, `livelli`, `rr_basso`, `troppo_lontano`, `gia_presente`, `troppi_avvisi` |

Se il file non è leggibile, in `scartati` compare il nome del file con `file_non_valido`.
Direzione, livelli e spiegazioni non vengono mai pubblicati.

### Sintassi

Una riga per avviso:

```
COIN | timeframe | condizione & condizione | scade AAAA-MM-GG | nota
TAO | 4h | chiusura_sotto 180 & delta<0 | scade 2027-01-02 | P1 short retest POC
```

Campi facoltativi, tra la condizione e la scadenza:

```
COIN | timeframe | condizione | LONG/SHORT | entrata PREZZO limite/mercato | stop PREZZO | tp PREZZO1 PREZZO2 | annulla condizione | valido_se condizione | scade AAAA-MM-GG | nota
```

- `entrata`, `stop` e `tp` (uno o due obiettivi) vanno insieme e richiedono `LONG` o `SHORT`. `annulla` richiede questi campi, `valido_se` si può usare anche da solo.
- `valido_se` è controllata sulla stessa candela del trigger. `annulla` è controllata dalla candela successiva.
- **Questi campi non vengono pubblicati**: in questo file un avviso con trade compare solo con condizione, scadenza e nota.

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

Al posto di `X` si può scrivere una media fissa: `MM200_1G`, `MM50_1G`, `EMA21_1S`, `MM50_1S`. Esempi: `tocco MM50_1G`, `chiusura_sopra MM200_1G & delta>0`.
Vale il valore della media in quel momento, con il prezzo della candela controllata come ultima chiusura.

I prezzi delle condizioni sono quelli dei futures Bitget. Ogni avviso scatta una volta sola.
È valido fino alle 23:59 (Europe/Rome) del giorno di scadenza.
