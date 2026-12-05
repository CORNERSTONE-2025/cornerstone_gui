# CORNERSTONE — report della notte 2026-12-04

## 1. Esito in breve

- **Notte buona: nessun fallimento.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip. Gli stati sono identici alla notte precedente (2026-12-03) e a tutte le notti dal 2026-11-27.
- **Il problema principale è che il data store è vecchio**: l'ultimo record SHARP NRT è del 2026-11-11 (22 giorni) e l'ultimo evento GOES del 2026-11-10 (23 giorni). P3.update dimostra che alle sorgenti ci sono dati nuovi (+23.923 righe NRT, +29.045 DEF, +197 eventi GOES).
- Resta lo scarto sistematico di InceptionTime rispetto al riferimento (P11, test TSS tra −0,067 e −0,079), invariato da 10 notti.
- Durata: dalle 20:00:06 alle 23:03:38 (circa 3 h 04 min), con largo anticipo sulla scadenza delle 06:30. Campaign exit code 0.

## 2. Tabella dei risultati

| | test | min | valori chiave |
|---|---|---|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA False, 29.6 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5.628.153 righe (ultimo 2026-10-06, 58 gg); NRT 4.746.570 righe (ultimo 2026-11-11, 22 gg) |
| ⚠️ | P2.goes | 0.00 | 33.536 eventi, ultimo 2026-11-10 (23 gg); 3.609 coppie HARP-NOAA |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.50 | M+: DEF 1.541 YES/48.393, NRT 1.323 YES/43.275; 4–5 s per etichettatura |
| ✅ | P4.determinism | 0.18 | identiche (43.275 righe) |
| ⏭️ | P4.legacy | 0.00 | manca `/data/cornerstone.sqlite` |
| ✅ | P5.def_xgb | 7.82 | test TSS 3h 0.594 · 6h 0.596 · 12h 0.581 · 24h 0.579; 21.325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.672; 17.457 campioni |
| ✅ | P5.def_all22 | 9.32 | 22 feature, test TSS 24h 0.796 |
| ✅ | P7.reproduce | 2.02 | dataset e metriche identici (max Δ = 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, 6 saltati alla re-importazione, import demo rifiutato |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; un riquadro d'errore in `compare` |
| ✅ | P1.package_tests | 0.08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.03 | 7 test, 0 falliti (120.9 s) |
| ✅ | P6.lstm | 18.19 | 5 epoche, 2 fold; test TSS 24h 0.500 |
| ✅ | P6.inceptiontime | 2.71 | test TSS 24h 0.506 |
| ✅ | P6.transformer | 7.57 | test TSS 24h 0.521 |
| ✅ | P6.minirocket | 2.81 | test TSS 24h **0.251** |
| ✅ | P3.update | 10.89 | GOES +197, harp_noaa +15, DEF +29.045, NRT +23.923 |
| ✅ | P6.other_models | 16.29 | 11/11 modelli funzionanti, test TSS 3h da 0.005 a 0.476 |
| ⚠️ | P11.inceptiontime_full | 100.71 | CV test TSS 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498 (Δ −0.079…−0.067) |
| ✅ | P12.store_unchanged | 0.01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail`. Nel log c'è comunque un traceback, che non fa fallire il test ma va segnalato:

- **`logs/P10.gui_pages.log`**: Streamlit non riesce a convertire un dataframe in Arrow e lo corregge da solo:
  ```
  pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
  'Conversion failed for column trn-20261204-202021-4bac with type object')
  ```
  Probabile causa: `Pipeline.diff` (`cs_gui/pipeline.py:542`) crea una colonna per ogni artefatto con valori di tipo misto (interi e liste/stringhe). La tabella viene mostrata in `app/views/experiments.py:151` (scheda "Compare with"). L'attribuzione a quella pagina è dedotta dall'ordine di render e dal nome della colonna, non è dimostrata dal log. Il traceback compare in tutte le 10 notti precedenti. Una soluzione è convertire in `str` le colonne dei valori prima di `st.dataframe`.
  Riproduzione: `NIGHTLY_ONLY=P10.gui_pages scripts/nightly/run.sh --quick`.

## 4. Criticità e avvertimenti

- **P2.sharp / P2.goes (warn), il data store non viene aggiornato.** Il ritardo cresce di 1 giorno a notte da almeno il 2026-11-25 (NRT: 13 → 22 giorni). Per DEF il ritardo è di 58 giorni e la soglia è 90 (`campaign.py:296`): con questo ritmo anche DEF andrà in warn tra circa un mese. P3.update funziona (exit 0) ma lavora su una copia, quindi serve un aggiornamento vero del store. Altre anomalie minori in GOES: 22 eventi senza picco, 1 satellite `////` e 5 eventi `SDO`. In DEF, `LAT_MIN` è nullo nel 4,77% dei record (268.247 record con patch vuota).
- **P11.inceptiontime_full (warn).** I Δ sono identici alla terza cifra in ogni notte dal 2026-11-25: il training è deterministico e lo scarto è sistematico, non casuale. Il riferimento (`campaign.py:50-52`) è un esperimento della GUI del 2026-11-12 con "random split". Il test invece usa lo split prodotto da `_split_cfg` (`campaign.py:513`), la cui strategia viene da `split_config.example.json` del package. Probabilmente le due configurazioni non coincidono, oppure il riferimento va aggiornato, ma dai file non si può stabilire quale delle due.
- **P5.def_all22**: test TSS 0.796 contro 0.579 con le feature "clean" (+0.22 sullo stesso split). Lo scarto è sospetto: le 5 keyword escluse dalle feature clean potrebbero portare informazione impropria. Il test controlla solo che le feature siano 22, quindi passa comunque.
- **TSS molto bassi** con training brevi: MINIROCKET 0.251 (val 0.383), Autoformer 0.005, ROCKET 0.048, LightTS 0.184. Sono smoke test (1–5 epoche), ma Autoformer e ROCKET sono praticamente al livello del caso.
- **Durate a scatti di circa +5 min.** Rispetto al 2026-12-03, P5.def_xgb passa da 2.81 a 7.82 min (training+inference da 1.9 a 6.9), P5.def_all22 da 4.31 a 9.32 e Pyraformer da 0.6 a 5.6. Nella stessa notte P7.reproduce scende da 7.03 a 2.02. Gli aumenti sono sempre di circa +5,0 min e da una notte all'altra colpiscono test diversi (def_xgb 7.82 anche il 2026-11-25, def_all22 9.32 anche il 2026-11-27), con codice invariato. Fa pensare a un'attesa o a un timeout fisso di 5 min in qualche passo, ma la causa non risulta dai log.
- **P3.update**: il download FTP diretto di GOES va in timeout (`TimeoutError`) e passa al fallback urllib, come nelle notti precedenti.
- **P10.gui_pages**: la pagina `compare` mostra "comparison NOT valid…". È un messaggio atteso, perché le inferenze provengono da split diversi.
- **Disco**: 29.6 GB liberi, stabili rispetto al 2026-12-03, ma erano 53.9 GB il 2026-11-25 (circa −2,4 GB a notte fino al 2026-12-03). Conviene controllare la crescita di workspace e cache.

## 5. Confronto con le notti precedenti

Ci sono 9 notti complete precedenti, dal 2026-11-25 al 2026-12-03, più 2 run `_quick`.

- **Stati**: nessun cambiamento rispetto al 2026-12-03. Il 2026-11-25 fallivano P6.minirocket (`numba` mancante) e P3.update (exit 1), e P6.other_models era in warn (ROCKET). Il 2026-11-26 P3.update falliva ancora. Dal 2026-11-27 tutto è stabile.
- **Metriche (soglia 0.03 TSS)**: nessuna variazione. XGBoost DEF/NRT/all22, LSTM, InceptionTime, Transformer e P11 sono identici. MINIROCKET +0.002, ROCKET −0.018 (0.0656 → 0.0476).
- **Durate (+50% rispetto al 2026-12-03)**: P5.def_xgb +178% (2.81 → 7.82), P5.def_all22 +116% (4.31 → 9.32), P6.other_models +66% (9.82 → 16.29; Pyraformer 0.6 → 5.6, ONEFITSALL 1.7 → 3.2). In calo: P7.reproduce (7.03 → 2.02) e P3.update (18.69 → 10.89). Vedi il punto sui "+5 min" nella sezione 4.
- Commit del package e della GUI invariati dal 2026-11-27, quindi le variazioni non vengono dal codice.

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite` non è presente (il vecchio database è opzionale). Viene saltato in tutte le notti. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`): 49 file, 652 MB, manifest verificato e invariato a fine notte.

| serie | righe | HARP | periodo | ritardo |
|---|---|---|---|---|
| SHARP DEF | 5.628.153 | 8.301 (max 15222) | 2010-04-30 → 2026-10-06 | 58 gg |
| SHARP NRT | 4.746.570 | 10.749 (max 14198) | 2012-09-14 → 2026-11-11 | 22 gg |
| GOES eventi | 33.536 (C 20.647, M 2.760, X 155) | — | 2010 → 2026-11-10 | 23 gg |

**Tempi dei passi della pipeline (min)**

| catena | labels | dataset | split | training+inference | totale |
|---|---|---|---|---|---|
| DEF XGBoost | 0.1 | 0.3 | 0.6 | 6.9 | 7.82 |
| NRT XGBoost | 0.2 | 0.2 | 0.6 | n.d. | 1.95 |
| DEF all22 XGBoost | 0.1 | 0.6 | 1.0 | n.d. | 9.32 |
| Aggiornamento store (copia) | — | — | — | — | 10.9 (DEF 158 s, NRT 435 s) |
| InceptionTime completo | — | — | — | 1.67 h | 100.71 |

**Metriche dei modelli (test TSS dell'inferenza)**

| modello | dati | 3h | 6h | 12h | 24h |
|---|---|---|---|---|---|
| XGBoost | DEF clean | 0.594 | 0.596 | 0.581 | 0.579 |
| XGBoost | NRT clean | — | — | — | 0.672 |
| XGBoost | DEF all 22 | — | — | — | 0.796 |
| InceptionTime 100 ep. (inferenza) | DEF | 0.519 | 0.520 | 0.531 | 0.493 |
| InceptionTime 100 ep. (riferimento CV) | DEF | 0.610 | 0.588 | 0.590 | 0.569 |
| LSTM / InceptionTime / Transformer / MINIROCKET (5 ep.) | DEF | — | — | — | 0.500 / 0.506 / 0.521 / 0.251 |

Nessuna fuga di dati negli split: 0 HARP condivisi tra test e train/val, 0 per fold.

![SHARP records per month](figures/sharp_records_per_month.png)
![GOES events per year](figures/goes_events_per_year.png)
![Share of YES labels](figures/labels_yes_rate.png)

## 8. Ambiente

- **Package** `cornerstone_db_package` `1b8faac` (main, pulito). **GUI** `871c1a2` (main, pulito).
- Python 3.10.22, torch 2.9.1+cpu, xgboost-cpu 3.1.2, numpy 2.2.6, pandas 2.3.3, sktime 0.39.0.
- 12 CPU, 24.6 GB RAM, **CUDA non disponibile** (tutti i training su CPU), 29.6 GB di disco libero.
- **Build dell'immagine Docker**: ok in 4 s (`build.json`), immagine `cornerstone-gui:latest`, quasi tutti i layer da cache. Il package è stato preso da GitHub `main` @ `1b8faac`. Avviso innocuo nel `run.log`: "Docker Compose is configured to build using Bake, but buildx isn't installed".
