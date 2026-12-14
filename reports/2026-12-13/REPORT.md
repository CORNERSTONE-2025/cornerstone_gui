# CORNERSTONE — report della notte 2026-12-13

## 1. Esito in breve

- **Esito: verde con avvertimenti noti.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip. Gli esiti sono identici a quelli della notte 2026-12-12 (4 test non-pass in ogni notte dal 2026-11-27).
- Il problema principale è che il **data store non viene aggiornato**: l'ultimo record NRT risale a 31 giorni fa, l'ultimo evento GOES a 32 giorni fa e l'ultimo DEF a 67 giorni fa. P3.update dimostra che su JSOC/NOAA ci sono dati nuovi (+40.029 righe NRT, +34.824 DEF, +249 eventi GOES).
- La differenza di P11 (InceptionTime completo) rispetto al riferimento resta di −0,07/−0,08 TSS su tutte le finestre, con gli stessi valori della notte precedente.
- La campagna è finita **in tempo**: è durata dalle 20:00:07 alle 22:49:08 (circa 2 h 49 min), con una scadenza alle 06:30 (exit code 0).

## 2. Tabella dei risultati

| | test | min | valori chiave |
|---|---|---|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA no, 24.1 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5.628.153 righe (ultimo record 2026-10-06, 67 g); NRT 4.746.570 righe (ultimo record 2026-11-11, **31 g**) |
| ⚠️ | P2.goes | 0.00 | 33.536 eventi, ultimo evento 2026-11-10 (**32 g**) |
| ✅ | P9.validation | 0.12 | 25/25 controlli |
| ✅ | P4.labeling | 0.49 | YES DEF C/M/X 6.689/1.541/145 su 48.393; NRT 5.716/1.323/121 su 43.275; 4–5 s ciascuno |
| ✅ | P4.determinism | 0.18 | identiche (43.275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 7.82 | test TSS 3h 0.594 · 6h 0.596 · 12h 0.581 · 24h 0.579; 21.325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.672; 17.457 campioni |
| ✅ | P5.def_all22 | 4.21 | 22 feature, test TSS 24h **0.796** |
| ✅ | P7.reproduce | 2.02 | dataset e metriche identici (max Δ 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, re-import saltati 6, import demo rifiutato |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; un box di errore in `compare` |
| ✅ | P1.package_tests | 0.08 | 30/30 |
| ✅ | P1.gui_unit | 0.09 | 236/236 |
| ✅ | P1.gui_integration | 2.09 | 7/7 (124 s) |
| ✅ | P6.lstm | 18.09 | test TSS 24h 0.500 (val 0.606) |
| ✅ | P6.inceptiontime | 2.66 | test TSS 24h 0.506 (val 0.614) |
| ✅ | P6.transformer | 7.87 | test TSS 24h 0.521 (val 0.636) |
| ✅ | P6.minirocket | 2.76 | test TSS 24h **0.268** (val 0.369) |
| ✅ | P3.update | 9.17 | GOES +249, harp_noaa +15, DEF +34.824, NRT +40.029 (su una copia) |
| ✅ | P6.other_models | 9.62 | 11/11 modelli funzionanti, test TSS 3h tra 0.005 e 0.476 |
| ⚠️ | P11.inceptiontime_full | 99.54 | CV test TSS 0.531/0.516/0.524/0.498 (3/6/12/24h), Δ da −0.067 a −0.079 |
| ✅ | P12.store_unchanged | 0.00 | 49 file invariati |

## 3. Cosa non funziona

**Nessun test è in `fail`.** I tre test della suite P1 sono tutti passati (30 + 236 + 7). Nessun log contiene un traceback che abbia fatto fallire un test. L'unico traceback presente è segnalato nella sezione 4.

## 4. Criticità e avvertimenti

**Warn**
- **P2.sharp e P2.goes: il data store è vecchio.** NRT ha 31 giorni di ritardo (la soglia è 7 giorni, `campaign.py:296`). L'ultimo evento GOES è del 2026-11-10. DEF ha 67 giorni di ritardo: è sotto la soglia di 90 giorni, ma è comunque al 2026-10-06. P3.update gira solo su una copia (`/nightly/store_copy`) e P12 conferma che lo store reale non viene toccato. Quindi lo store di produzione va aggiornato a mano oppure con un job dedicato. Durante P3 il download FTP diretto di GOES 2026 è andato in timeout (`TimeoutError: timed out`). Il fallback via urllib ha funzionato.
- **P11.inceptiontime_full.** I valori sono 0.531/0.516/0.524/0.498 contro un riferimento di 0.610/0.588/0.590/0.569 (`REFERENCE_INCEPTIONTIME_TEST_TSS`, `campaign.py:52`). Il TSS di inferenza è simile (0.519/0.520/0.531/0.493). L'addestramento ha richiesto 1.65 h, contro le ~6 h stimate nel piano. I delta sono identici a quelli del 2026-12-12 e il training_hours è stabile tra 1.65 e 1.72 dal 2026-12-01. È quindi uno scarto sistematico e non casuale: va capito se il riferimento è stato ottenuto con una configurazione diversa (epoche effettive, early stopping, dati) oppure se c'è una regressione. Dai file non si può stabilire.

**Valori sospetti in test passati**
- **P5.def_all22**: con tutte le 22 keyword SHARP il TSS è 0.796, contro 0.579 delle 17 feature "pulite" (+0.22). Il valore è stabile da notte a notte, ma un salto così grande merita una verifica: va escluso che il set `all` contenga grandezze che anticipano l'etichetta (leakage).
- **Modelli deboli**: MINIROCKET ha un test TSS 24h di 0.268. In P6.other_models (1 epoca, 1 fold) Autoformer arriva a 0.0048 e ROCKET a 0.0438, cioè praticamente senza capacità predittiva. LightTS è a 0.184 e ONEFITSALL a 0.240.
- **Gap tra validazione e test**: per XGBoost DEF il CV val TSS è circa 0.667 e il test circa 0.58. Nei modelli P6 la val supera il test di 0.10–0.12.
- **P5.def_xgb è lento**: train+inferenza ha richiesto 6.9 min, contro 1.9 min in quasi tutte le notti. Lo stesso valore di 6.9 min compare anche il 2026-12-04, quindi sembra un rallentamento intermittente (con gli stessi commit).
- **P10.gui_pages**:
  - La pagina `compare` mostra `st.error` ("Window **24h**: comparison NOT valid — the evaluated samples differ; different inference sources; different splits…", `app/views/compare.py:75`). Sembra la guardia di validità che reagisce alle inferenze eterogenee del workspace, non un bug.
  - Nel log `logs/P10.gui_pages.log` c'è anche un `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261213-201514-3624`. Streamlit lo corregge da solo. Viene probabilmente dalla tabella di `pipeline.diff` (`app/views/experiments.py:151` o `app/views/models.py:175`), che mescola liste e interi nella stessa colonna. È cosmetico.
- **Dati**:
  - DEF ha `LAT_MIN` nullo nel 4.77% dei record e 268.247 record "a patch vuota". In NRT entrambi sono 0.
  - GOES: 22 eventi senza picco, 1 evento con satellite `////` e 5 con `SDO`.
  - Il labeling usa 33.525 eventi, contro i 33.536 dello store (11 in meno, motivo non determinabile).
  - Eventi non associati: in NRT sono 4.708, in DEF 1.114.
- **Disco**: restano 24.1 GB liberi (25 GB la notte prima) e il bundle di P8 pesa ~1 GB. Per ora non è critico.

## 5. Confronto con le notti precedenti

Ho confrontato con 20 run precedenti (dal 2026-11-25). I commit sono gli stessi (`1b8faac` / `871c1a2`) almeno dal 2026-12-01.

- **Esiti**: nessun cambiamento rispetto al 2026-12-12. Restano gli stessi 3 warn e 1 skip.
- **TSS cambiati di più di 0.03** (rispetto al 2026-12-12):
  - MINIROCKET 24h: 0.211 → 0.268 (+0.058).
  - ROCKET 3h (other_models): 0.080 → 0.044 (−0.036). È rumoroso: dal 2026-12-01 ha oscillato tra −0.001 e 0.124.
  - Tutte le altre metriche (XGBoost, LSTM, InceptionTime, Transformer, P11) sono identiche.
- **Durate cresciute di più del 50%**:
  - P5.def_xgb: 2.76 → 7.82 min (+183%; train+inferenza 1.9 → 6.9 min).
  - Sono invece più veloci P3.update (27.0 → 9.2 min) e P6.other_models (14.7 → 9.6 min; DLinear 5.5 → 0.5 min).

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite` (il database precedente, opzionale) non è presente su questa macchina. È saltato anche in tutte le notti precedenti. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato)

| serie | righe | HARP | intervallo | ritardo |
|---|---|---|---|---|
| SHARP DEF | 5.628.153 | 8.301 | 2010-04-30 → 2026-10-06 | 67 g |
| SHARP NRT | 4.746.570 | 10.749 | 2012-09-14 → 2026-11-11 | 31 g |
| GOES eventi | 33.536 (C 20.647, B 9.873, M 2.760, X 155, A 101) | — | 2010 → 2026-11-10 | 32 g |
| HARP-NOAA | 3.609 coppie | — | — | — |

**Tempi della pipeline** (min)

| catena | labels | dataset | split | train+inferenza | totale |
|---|---|---|---|---|---|
| DEF M+ XGBoost | 0.1 | 0.3 | 0.6 | 6.9 | 7.82 |
| NRT M+ XGBoost | 0.2 | 0.2 | 0.6 | n/d | 1.95 |
| DEF all22 XGBoost | 0.1 | 0.6 | 1.0 | n/d | 4.21 |

Il labeling di una singola configurazione richiede 4.2–5.4 s. L'aggiornamento incrementale ha richiesto 549 s (DEF 127 s, NRT 371 s).

**Metriche dei modelli** (test TSS di inferenza)

| modello | dati | 3h | 6h | 12h | 24h |
|---|---|---|---|---|---|
| XGBoost (17 feature) | DEF | 0.594 | 0.596 | 0.581 | 0.579 |
| XGBoost | NRT | — | — | — | 0.672 |
| XGBoost (22 feature) | DEF | — | — | — | 0.796 |
| LSTM (5 ep, 2 fold) | DEF | — | — | — | 0.500 |
| InceptionTime (5 ep, 2 fold) | DEF | — | — | — | 0.506 |
| Transformer (5 ep, 2 fold) | DEF | — | — | — | 0.521 |
| MiniRocket (5 ep, 2 fold) | DEF | — | — | — | 0.268 |
| InceptionTime completo (P11) | DEF | 0.519 | 0.520 | 0.531 | 0.493 |

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Tasso di YES delle etichette](figures/labels_yes_rate.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Commit**: package `1b8faac4eb0e` (main, da GitHub, pulito); GUI `871c1a2c3917` (main, pulito).
- **Hardware**: 12 CPU, 24.6 GB di RAM, nessuna CUDA (torch `2.9.1+cpu`; `cupy-cuda12x` è installato ma non viene usato), 24.1 GB di disco libero.
- **Software**: Python 3.10.22, numpy 2.2.6, pandas 2.3.3, h5py 3.15.1, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0.
- **Build dell'immagine**: OK in 4 s (`cornerstone-gui:latest`, terminata alle 20:00:06). Quasi tutti i layer erano in cache, solo il layer dell'app è stato ricopiato. Il log riporta un avviso: "Docker Compose is configured to build using Bake, but buildx isn't installed" (non bloccante).
