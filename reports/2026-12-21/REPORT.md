# CORNERSTONE — rapporto della notte 2026-12-21

## 1. Esito in breve

- **Notte buona, nessun test fallito**: ✅ 20 pass · ⚠️ 4 warn · ❌ 0 fail · ⏭️ 1 skip (25 test).
- `P3.update` torna a passare (ieri era fallito per HTTP 503/timeout JSOC): aggiornamento completo in 5.4 min.
- Avvertimenti principali: `P11.inceptiontime_full` è ancora sotto il riferimento di 0.07–0.08 TSS (è così in ogni notte completa dal 2026-11-25). Il data store non viene aggiornato da 39–75 giorni. Lo spazio libero su disco è sceso a **19.4 GB**, sotto la soglia di 20 GB, e cala di ~0.6 GB a notte (probabile causa nella §4).
- La campagna è partita alle 20:00:12 ed è finita alle 23:00:23, 7.5 h prima della scadenza delle 06:30. Exit code 0.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---|---|
| ⚠️ | P0.env | 0.02 | 19.4 GB liberi (< 20 GB raccomandati); 12 CPU, 24.6 GB RAM, CUDA no |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 75 gg fa); NRT 4,746,570 (39 gg fa) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi; ultimo il 2026-11-10 (40 gg fa) |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.51 | M+: DEF 1,541 YES/48,393, NRT 1,323 YES/43,275; 4–6 s per etichettatura |
| ✅ | P4.determinism | 0.18 | identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2.81 | test TSS 3h 0.594 · 6h 0.596 · 12h 0.581 · 24h 0.579; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.90 | test TSS 24h 0.672; 17,457 campioni |
| ✅ | P5.def_all22 | 9.32 | 22 feature, test TSS 24h **0.796** |
| ✅ | P7.reproduce | 2.02 | array e metriche identici (max Δ = 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, re-import saltati 6, import demo rifiutato |
| ✅ | P10.gui_pages | 0.10 | 11 pagine, 0 eccezioni; box di errore in `compare` |
| ✅ | P1.package_tests | 0.16 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 7.06 | 7 test, 0 falliti (422 s) |
| ✅ | P6.lstm | 18.34 | test TSS 24h 0.500 (val 0.606) |
| ✅ | P6.inceptiontime | 2.71 | test TSS 24h 0.506 (val 0.614) |
| ✅ | P6.transformer | 7.72 | test TSS 24h 0.521 (val 0.636) |
| ✅ | P6.minirocket | 2.81 | test TSS 24h **0.269** (val 0.381) |
| ✅ | P3.update | 5.42 | DEF +57,414, NRT +44,991, GOES +286, harp_noaa +32 |
| ✅ | P6.other_models | 13.98 | 11/11 modelli funzionano, 0 falliti |
| ⚠️ | P11.inceptiontime_full | 104.76 | CV test TSS 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498 (Δ −0.067…−0.079) |
| ✅ | P12.store_unchanged | 0.00 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` questa notte.

## 4. Criticità e avvertimenti

**Warn**

- **P0.env: disco.** Ci sono 19.4 GB liberi e la soglia è 20 GB (`campaign.py:226`). Secondo `NIGHTLY_TESTS.md` una notte completa richiede 20–30 GB. Il calo è regolare: 53.9 GB il 2026-11-25, 29.6 GB il 12-03, 20.0 GB il 12-20, cioè ~0.6 GB a notte. **Probabile causa**: `run.sh:60` imposta `HOME=/nightly`, quindi ogni cartella di esecuzione accumula la propria `.cache` (526 MB stanotte: modello HuggingFace `gpt2` e cache numba di ROCKET), più `.clearml` (18 MB) e `.mpl`. La pulizia di `run.sh:72-73` cancella solo `workspace` e `workspace_demo`. Le `.cache` sono ancora presenti nelle cartelle vecchie, per esempio `2026-12-01/.cache/huggingface/...`. A questo ritmo `P3.update`, che si salta da solo se lo spazio libero è inferiore a 3× la dimensione dello store (`campaign.py:817`), e i training rischiano di restare senza spazio nel giro di qualche settimana.
- **P2.sharp / P2.goes: store fermo.** Ultimo record NRT: 2026-11-11 22:11 (39 gg, soglia 7). Ultimo evento GOES: 2026-11-10 (40 gg). DEF arriva al 2026-10-06 (75 gg) ed è sotto la propria soglia di 90 gg (`campaign.py:296`), ma la supererà verso il 2027-01-05. `P3.update` dimostra che le sorgenti hanno dati nuovi e che l'aggiornamento funziona in ~5 min: conviene aggiornare lo store reale dalla pagina Data.
- **P11.inceptiontime_full.** La CV media del test TSS è 0.531/0.516/0.524/0.498 (3/6/12/24h), contro un riferimento di 0.610/0.588/0.590/0.569 (`campaign.py:52`, esperimento GUI del 2026-11-12, che il commento descrive come "random split"). Valori e delta sono identici a quelli del 2026-12-20, quindi lo scarto è deterministico e non dovuto al rumore. Il warn c'è in ogni notte completa dal 2026-11-25. Dai file non si ricava la causa: il riferimento potrebbe usare split/configurazione diversi da quelli della catena nightly, oppure potrebbe essere da aggiornare. Il training è durato 1.74 h, non le ~6 h indicate in `NIGHTLY_TESTS.md` (che cita 22 core; qui ce ne sono 12).

**Sospetti anche se i test sono passati**

- **P5.def_all22: TSS 0.796 contro 0.579** con le 17 feature "clean" (+0.22). È un salto molto grande. Che il set "clean" sia separato (`CLEAN_FEATURES`, `campaign.py:54`) suggerisce che le 5 keyword aggiuntive siano considerate a rischio (per esempio leakage o dipendenza dalla dimensione della regione). Il test controlla solo che le feature siano 22 e non verifica la metrica (`campaign.py:630-632`). Il valore è identico al 12-20.
- **P6.minirocket**: test TSS 0.269 (val 0.381), molto più basso degli altri modelli neurali (0.50–0.52). I test P6 non applicano soglie sul TSS (`campaign.py:776-778`), quindi passa comunque. In `P6.other_models`, con 1 epoca e 1 fold, alcuni modelli sono quasi a zero: Autoformer 0.005 e ROCKET 0.052; LightTS è a 0.184. È uno smoke test, ma questi valori indicano modelli che di fatto non imparano.
- **Gap val→test** sistematico su XGBoost DEF (CV val ~0.667, CV test ~0.584) e sui modelli neurali (−0.09/−0.12).
- **P10.gui_pages**: la pagina `compare` mostra "comparison NOT valid — the evaluated samples differ; different inference sources; different splits". Per `campaign.py:715-716` è un messaggio previsto sui dati. Il log `logs/P10.gui_pages.log` contiene però anche un `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261221-201525-333a`: una tabella di una pagina ha una colonna di tipo misto, che Streamlit corregge da sé. Dal log non si capisce quale pagina sia.
- **P3.update**: "GOES 2026: direct FTP failed (TimeoutError: timed out)", poi recuperato via urllib. Il fallback funziona, ma l'FTP diretto non risponde.
- **Qualità dati (stabili rispetto a ieri)**: DEF ha 268,247 record con patch vuota e `LAT_MIN` nullo nel 4.77% dei casi (NRT 0). In GOES ci sono 22 eventi senza picco, 1 evento con satellite `////` e 5 con `SDO`. Il labeling usa 33,525 eventi contro i 33,536 dello store (11 in meno, motivo non indicato). Gli eventi NRT non associati sono 4,708, contro 1,114 in DEF.
- **Durate**: `P5.def_all22` 9.32 min (di solito 4.2–4.3) e `P1.gui_integration` 7.06 min (di solito ~2.1). Vedi §5.

## 5. Confronto con le notti precedenti

Ci sono 28 esecuzioni precedenti (dal 2026-11-25, comprese 2 `_quick`). Package `1b8faac` e GUI `871c1a2` sono invariati dal 2026-11-27, quindi le differenze non vengono dal codice.

| cosa | 2026-12-20 | 2026-12-21 | nota |
|---|---|---|---|
| P0.env stato | ✅ (20.0 GB) | ⚠️ (19.4 GB) | soglia superata, trend in §4 |
| P3.update stato | ❌ exit −1 dopo 120 min (HTTP 503 JSOC, proxy timeout) | ✅ 5.4 min | storico: ❌ anche 11-25, 11-26 (e nelle due `_quick`) |
| P5.def_all22 durata | 4.31 min | 9.32 min (+116%) | era già successo il 12-04 (9.32): intermittente |
| P1.gui_integration durata | 2.09 min | 7.06 min (+238%) | ~7 min anche il 12-10 e il 12-17: intermittente |
| P1.package_tests durata | 0.08 min | 0.16 min (+100%) | 3.8 s → 8.6 s, irrilevante |
| P6.other_models | Reformer 5.6 min, Nonstationary_T. 0.6 | Reformer 0.6, Nonstationary_T. 5.6 | totale invariato (14.0 min): i tempi dei due modelli sono semplicemente invertiti |

- **Metriche**: nessuna variazione superiore a 0.03 TSS. Tutti i TSS XGBoost, LSTM, InceptionTime, Transformer e P11 sono identici a ieri. MiniRocket passa da 0.266 a 0.269 e ROCKET da 0.058 a 0.052.
- **Stati stabili**: `P2.sharp` è ⚠️ in tutte le notti, `P2.goes` lo è dal 2026-11-26, `P11` in ogni notte completa. Nelle 28 notti nessun altro fail oltre a `P3.update` e a `P6.minirocket` (solo il 2026-11-25).

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite` non è presente sulla macchina; il vecchio database è opzionale. Per abilitare il test basta copiare `cornerstone.sqlite` nella cartella dati. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato, invariato a fine notte)

| dataset | righe | HARP | periodo | ritardo |
|---|---|---|---|---|
| sharp/DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 → 2026-10-06 | 75 gg |
| sharp/NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 → 2026-11-11 | 39 gg |
| goes/swpc_events | 33,536 (C 20,647 · M 2,760 · X 155) | — | 2010 → 2026-11-10 | 40 gg |
| harp_noaa | 3,609 coppie | — | — | — |

Con l'aggiornamento (sulla copia) si arriverebbe a DEF 5,685,567, NRT 4,791,561, GOES 33,822 e harp_noaa 3,641.

**Tempi della pipeline (min)**

| catena | labels | dataset | split | train+inferenza |
|---|---|---|---|---|
| DEF clean (P5.def_xgb) | 0.1 | 0.3 | 0.6 | 1.9 |
| NRT clean (P5.nrt_xgb) | 0.2 | 0.2 | 0.6 | n.d. |
| DEF all22 (P5.def_all22) | 0.1 | 0.6 | 1.0 | n.d. |

Sei etichettature DEF/NRT × C/M/X: 4.4–5.5 s ciascuna. Aggiornamento JSOC/NOAA: 324 s (DEF 70 s, NRT 186 s). Bundle export+import: 3.9 s.

**Metriche dei modelli (test TSS dell'inferenza, split DEF M+)**

| modello | config | 3h | 6h | 12h | 24h | durata |
|---|---|---|---|---|---|---|
| XGBoost (17 feature) | 5 fold | 0.594 | 0.596 | 0.581 | 0.579 | 1.9 min |
| XGBoost NRT | 5 fold | — | — | — | 0.672 | — |
| XGBoost (22 feature) | 5 fold | — | — | — | 0.796 | — |
| LSTM | 5 ep, 2 fold | — | — | — | 0.500 | 18.3 min |
| InceptionTime | 5 ep, 2 fold | — | — | — | 0.506 | 2.7 min |
| Transformer | 5 ep, 2 fold | — | — | — | 0.521 | 7.7 min |
| MiniRocket | 5 ep, 2 fold | — | — | — | 0.269 | 2.8 min |
| InceptionTime full | 100 ep, 5 fold | 0.519 | 0.520 | 0.531 | 0.493 | 1.74 h |

Altri modelli (1 epoca, 3h): Informer 0.476, Reformer 0.469, Pyraformer 0.462, TimesNet 0.457, Nonstationary_Transformer 0.443, DLinear 0.368, FEDformer 0.339, ONEFITSALL 0.240, LightTS 0.184, ROCKET 0.052, Autoformer 0.005.

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)
![Percentuale di etichette YES per anno](figures/labels_yes_rate.png)

Le curve SHARP mostrano il calo dell'ultimo mese parziale (ottobre per DEF, novembre per NRT), coerente con lo store fermo.

## 8. Ambiente

- **Commit**: package `cornerstone_db_package` `1b8faac4eb0e868698d394064752a31e2ad36af0` (main, pulito); GUI `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (main, pulito).
- **Hardware**: 12 CPU, 24.6 GB RAM, CUDA non disponibile (training su CPU); 19.4 GB liberi sul disco dei risultati. Il workspace di questa notte occupa 5.3 GB.
- **Software**: Python 3.10.22, torch 2.9.1+cpu, xgboost-cpu 3.1.2, numpy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, sktime 0.39.0, h5py 3.15.1.
- **Build dell'immagine** (`build.json`): ok in 6 s, finita alle 20:00:11. Quasi tutti i layer erano in cache; l'`ADD` del package ha risolto `main` a `1b8faac`. Unico avviso: "Docker Compose is configured to build using Bake, but buildx isn't installed" (innocuo).
- **Nota sul passo report** (`report.log`): la sessione di login di Claude Code può scadere fra adesso e il 2026-12-23. Per i job non presidiati conviene `claude setup-token`, altrimenti i prossimi rapporti potrebbero mancare.
