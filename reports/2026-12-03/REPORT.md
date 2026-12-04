# CORNERSTONE — report della notte 2026-12-03

## 1. Esito in breve

- **Verdetto: tutto funziona, nessun test fallito.** ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (25 test, campagna completa, non `--quick`).
- Problema principale: **il data store non viene aggiornato da settimane** (ultimo record NRT 2026-11-11, 21 giorni; ultimo evento GOES 2026-11-10, 22 giorni). L'aggiornamento di prova su una copia (`P3.update`) funziona, quindi manca solo l'aggiornamento del store reale.
- Il terzo warn (`P11.inceptiontime_full`, test TSS ~0,07 sotto il riferimento) è identico, al millesimo, in tutte le notti complete dal 2026-11-25: è uno scarto sistematico, non una regressione.
- Unica anomalia nuova: `P7.reproduce` ha impiegato 7,03 min contro 2,02 delle sei notti precedenti (risultato comunque identico).
- La notte è finita in tempo: 20:00:08 → 22:59:40 (≈ 3 h), scadenza 06:30, exit code 0.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0,02 | 12 CPU, 24,6 GB RAM, CUDA False, 29,6 GB liberi |
| ✅ | P2.manifest | 0,01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0,05 | DEF 5.628.153 righe / 8.301 HARP (fino al 2026-10-06); NRT 4.746.570 / 10.749 (fino al 2026-11-11, 21 gg) |
| ⚠️ | P2.goes | 0,00 | 33.536 eventi, ultimo 2026-11-10 (22 gg), 3.609 coppie HARP-NOAA |
| ✅ | P9.validation | 0,12 | 25/25 controlli superati |
| ✅ | P4.labeling | 0,50 | M+: DEF 1.541 YES / 48.393, NRT 1.323 YES / 43.275; 4–5 s per etichettatura |
| ✅ | P4.determinism | 0,18 | identiche (43.275 righe), invarianti S_s = C, L = 48 h ok |
| ⏭️ | P4.legacy | 0,00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2,81 | test TSS 3h 0,5942 · 6h 0,5964 · 12h 0,5811 · 24h 0,5793; 21.325 campioni |
| ✅ | P5.nrt_xgb | 1,95 | test TSS 24h 0,6721; 17.457 campioni |
| ✅ | P5.def_all22 | 4,31 | 22 feature, test TSS 24h 0,7962 |
| ✅ | P7.reproduce | 7,03 | dataset e metriche XGBoost identiche (Δ max 0,0) |
| ✅ | P8.bundle | 0,07 | 6 artefatti, 962,7 MB, re-import: 6 saltati; import in demo rifiutato |
| ✅ | P10.gui_pages | 0,09 | 11 pagine senza eccezioni; box di errore in `compare` |
| ✅ | P1.package_tests | 0,08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0,09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2,07 | 7 test, 0 falliti (123 s) |
| ✅ | P6.lstm | 18,14 | 5 epoche, 2 fold; test TSS 24h 0,5002 |
| ✅ | P6.inceptiontime | 2,66 | test TSS 24h 0,5063 |
| ✅ | P6.transformer | 7,72 | test TSS 24h 0,5213 |
| ✅ | P6.minirocket | 2,81 | test TSS 24h **0,2484** |
| ✅ | P3.update | 18,69 | GOES +184, harp_noaa +14, DEF +28.428, NRT +22.896 righe (sulla copia) |
| ✅ | P6.other_models | 9,82 | 11/11 modelli funzionanti |
| ⚠️ | P11.inceptiontime_full | 100,3 | test TSS CV 3h 0,531 · 6h 0,516 · 12h 0,524 · 24h 0,498 (Δ −0,067…−0,079) |
| ✅ | P12.store_unchanged | 0,01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` stanotte; nessun traceback in `results.json`.

L'unico traceback nei log è un avviso non bloccante in `logs/P10.gui_pages.log`:

```
pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
 'Conversion failed for column trn-20261203-201021-1d70 with type object')
```

Streamlit lo corregge da solo ("Applying automatic fixes"), quindi la pagina si vede. Il problema è una tabella con una colonna per artefatto che mescola liste e interi. Probabilmente si tratta del confronto tra configurazioni, `app/views/experiments.py:151` (`st.dataframe(pd.DataFrame(c.pipeline.diff(aid, other)))`; stessa forma in `app/views/models.py:175`). Che la pagina sia `experiments` lo deduco dall'ordine delle pagine nel log, non è certo. Soluzione semplice: convertire i valori in stringa prima di `st.dataframe`. Per riprodurlo: `NIGHTLY_ONLY=P10.gui_pages scripts/nightly/run.sh --quick`.

## 4. Criticità e avvertimenti

**Warn**
- **P2.sharp / P2.goes — store non aggiornato.** Ultimo record NRT 2026-11-11 22:11 (soglia 7 gg). Ultimo evento GOES 2026-11-10 20:23 (soglia 14 gg). Il ritardo cresce di un giorno a notte: era 13 gg il 2026-11-25. Il DEF arriva al 2026-10-06 (57 gg); la sua soglia è 90 gg, quindi a questo ritmo andrà in warn dal 2027-01-05 circa. `P3.update` dimostra che a monte ci sono dati nuovi (+22.896 righe NRT, +184 eventi GOES). Basta lanciare l'aggiornamento sul store reale.
- **P11.inceptiontime_full — TSS sotto il riferimento.** I valori sono identici in tutte le notti complete dal 2026-11-25 (CV test 3h 0,531 / 6h 0,516 / 12h 0,524 / 24h 0,498, contro 0,610 / 0,588 / 0,590 / 0,569). L'addestramento è quindi deterministico e lo scarto è sistematico. Il riferimento (`campaign.py:50-52`) viene da un esperimento GUI del 2026-11-12 su "random split" e sul store di quella data. Il test usa invece lo split di `P5.def_xgb` (`_split_cfg`, `campaign.py:513`). Con i soli file non si può stabilire se la differenza venga dallo split, dai dati o dalla configurazione. Conviene confrontare le due configurazioni oppure aggiornare il riferimento. Durata 100 min contro i 360 stimati.

**Sospetti nei test passati**
- **P6.minirocket**: test TSS 24h 0,2484, molto sotto gli altri modelli neurali (0,50–0,52). È anche il valore più basso della serie (0,27–0,33 nelle notti precedenti). È l'unico modello della P6 non deterministico tra una notte e l'altra.
- **P6.other_models**: con 1 epoca, Autoformer (0,0048) e ROCKET (0,0656) hanno TSS quasi nullo. Il test verifica solo che i modelli girino, ma questi due valori sono di fatto casuali.
- **P5.def_all22**: TSS 24h 0,7962 contro 0,5793 con le feature `clean` (+0,22), stabile ogni notte. Il set `all` (`cornerstone/processing/features.py:19`) contiene le grandezze estensive grezze (USFLUX, TOTUSJZ, TOTPOT, SAVNCPP…), che sono predittori forti. Il guadagno è quindi plausibile, ma va tenuto presente nei confronti.
- **P7.reproduce**: 7,03 min contro 2,02 nelle notti 11-26…12-02 (+248%). Non c'è un log per capire quale dei due passi (dataset o training) abbia rallentato.
- **Valori mancanti**: DEF ha LAT_MIN nullo nel 4,77% dei record, con 268.247 record a patch vuota (NRT: 0). `nan_ratio_overall` dei dataset vale 0,206 (DEF) e 0,307 (NRT).
- **GOES**: 22 eventi senza `tmax`, 1 evento con satellite `////`, 5 con `SDO`. Gli eventi nel store sono 33.536, ma la labeling ne usa 33.525: dai file non si ricava il motivo degli 11 esclusi.
- **P3.update**: la connessione FTP diretta GOES va in timeout ogni notte e si usa il fallback via urllib. Le richieste JSOC sono state più lente di ieri (blocco DEF 259 s contro 143 s, NRT 807 s contro 449 s), ma il totale è sceso (1120 s contro 1285 s).
- **P10.gui_pages**: la pagina `compare` mostra "comparison NOT valid … different splits". È atteso, perché confronta catene diverse, ed è presente ogni notte.
- **Disco**: 29,6 GB liberi, in calo costante (53,9 il 2026-11-25, 41,8 il 26, 36,8 il 28, 31,8 il 30, 30,6 il 2026-12-02). La cartella di stanotte occupa circa 5,8 GB (workspace 5,3 GB, `.cache` 0,5 GB). Conviene ripulire i workspace delle notti vecchie.

## 5. Confronto con le notti precedenti

Riferimento principale: 2026-12-02 (stessi commit). Run precedenti disponibili: 11-25 … 12-02, più due `_quick`.

- **Cambi di stato**: nessuno rispetto a 12-02 e 12-01. Le notti 11-25 e 11-26 avevano dei `fail`; dal 11-27 non ce ne sono più.
- **Metriche (|Δ TSS| > 0,03)**: nessuna rispetto a 12-02. Ci vanno vicino P6.minirocket (0,2684 → 0,2484, −0,020) e ROCKET in P6.other_models (0,0361 → 0,0656, +0,0295). Rispetto a 12-01, P6.minirocket perde 0,077 (0,3256 → 0,2484). Tutte le altre TSS (XGBoost DEF/NRT/all22, LSTM, InceptionTime, Transformer, P11, gli altri 9 modelli) sono identiche a quelle di ieri.
- **Durate (> +50%)**: P7.reproduce 2,02 → 7,03 min. Tra le durate in calo: P6.other_models 14,69 → 9,82 (TimesNet 5,7 → 0,7 min), P1.package_tests 0,19 → 0,08, P3.update 21,4 → 18,7.

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite` non c'è su questa macchina. Il vecchio database è opzionale (`campaign.py:46-47` cerca anche `CS_GUI_LEGACY_DB` e `/data/db/cornerstone.sqlite`). È saltato in tutte le notti.
- Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`): 49 file, 652 MB, manifest integro, non modificato dai test (P12).

| dataset | righe | HARP | periodo |
|---|---|---|---|
| sharp/DEF | 5.628.153 | 8.301 (max 15222) | 2010-04-30 → 2026-10-06 |
| sharp/NRT | 4.746.570 | 10.749 (max 14198) | 2012-09-14 → 2026-11-11 |
| goes/swpc_events | 33.536 (C 20.647, M 2.760, X 155) | — | 2010 → 2026-11-10 |
| harp_noaa | 3.609 coppie | — | — |

**Tempi della pipeline** (min, da `times_min`):

| catena | labels | dataset | split | training + inferenza |
|---|---|---|---|---|
| DEF clean (P5.def_xgb) | 0,1 | 0,3 | 0,6 | 1,9 |
| NRT clean (P5.nrt_xgb) | 0,2 | 0,2 | 0,6 | n.d. |
| DEF all (P5.def_all22) | 0,1 | 0,6 | 1,0 | n.d. |

La labeling singola richiede 4,3–5,4 s. L'aggiornamento JSOC/NOAA completo richiede 18,7 min.

**Metriche dei modelli** (TSS sul test da inferenza; per XGBoost DEF anche la media CV di val):

| modello | dati / training | 3h | 6h | 12h | 24h |
|---|---|---|---|---|---|
| XGBoost | DEF clean, 5 fold | 0,5942 | 0,5964 | 0,5811 | 0,5793 (val CV 0,6691) |
| XGBoost | NRT clean | — | — | — | 0,6721 |
| XGBoost | DEF all 22 | — | — | — | 0,7962 |
| LSTM | 5 ep, 2 fold | — | — | — | 0,5002 |
| InceptionTime | 5 ep, 2 fold | — | — | — | 0,5063 |
| Transformer | 5 ep, 2 fold | — | — | — | 0,5213 |
| MiniRocket | 5 ep, 2 fold | — | — | — | 0,2484 |
| InceptionTime | 100 ep, 5 fold (P11) | 0,5194 | 0,5201 | 0,5314 | 0,4933 |

Altri modelli (1 epoca, 3h): Informer 0,4758 · Reformer 0,4689 · Pyraformer 0,4619 · TimesNet 0,4568 · Nonstationary_Transformer 0,4431 · DLinear 0,3677 · FEDformer 0,3391 · ONEFITSALL 0,2396 · LightTS 0,1836 · ROCKET 0,0656 · Autoformer 0,0048.

Nessuna leakage: in tutti gli split, 0 HARP e 0 campioni condivisi tra test e train/val.

![SHARP records per month](figures/sharp_records_per_month.png)
![GOES events per year](figures/goes_events_per_year.png)
![Labels YES rate](figures/labels_yes_rate.png)

## 8. Ambiente

- **Commit**: package `cornerstone_db_package` `1b8faac` (HEAD di `main`, pulito), GUI `cornerstone_gui` `871c1a2` (`main`, pulito). Sono gli stessi di 12-02.
- **Hardware**: 12 CPU, 24,6 GB RAM, nessuna CUDA (torch 2.9.1+cpu; i modelli girano su `cpu`). Disco: 29,6 GB liberi.
- **Software**: Python 3.10.22, numpy 2.2.6, pandas 2.3.3, h5py 3.15.1, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0, clearml 2.0.2.
- **Build immagine Docker**: ok in 4 s (`build.json`, finita 2026-12-03T20:00:06Z). Quasi tutti i layer erano in cache e il package è stato preso da GitHub `main` a `1b8faac`. Unico avviso nel log: "Docker Compose is configured to build using Bake, but buildx isn't installed", innocuo.
