# CORNERSTONE — report della notte 2026-12-09

## 1. Esito in breve

- **Verdetto: nessun errore bloccante.** Su 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip. Il risultato coincide con tutte le notti dal 2026-11-27 (stessi commit `1b8faac` / `871c1a2`).
- Il problema più importante non viene da un test fallito. Il data store di produzione **non viene aggiornato**: l'ultimo record NRT è di 27 giorni fa e l'ultimo evento GOES di 28 giorni fa, e il ritardo cresce di 1 giorno a notte. Inoltre lo **spazio libero su disco scende in modo costante**: 24.5 GB oggi, 53.9 GB il 2026-11-25.
- InceptionTime completo (P11) resta 0.067–0.079 TSS sotto il riferimento, con gli stessi delta di ogni notte.
- La campagna è finita **in tempo**: 20:00:10 → 23:03:49, circa 7 h 26 min prima della scadenza delle 06:30. Exit code 0.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0.08 | 12 CPU, 24.6 GB RAM, CUDA False, 24.5 GB liberi |
| ✅ | P2.manifest | 0.07 | 49 file, 652 MB, tutti verificati |
| ⚠️ | P2.sharp | 0.07 | DEF 5,628,153 righe (ultimo record 63 gg fa); NRT 4,746,570 righe (27 gg fa) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi; ultimo 2026-11-10 (28 gg fa) |
| ✅ | P9.validation | 0.33 | 25/25 controlli |
| ✅ | P4.labeling | 0.50 | M+: DEF 1,541 YES/48,393 · NRT 1,323 YES/43,275; ~5 s per etichettatura |
| ✅ | P4.determinism | 0.18 | identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 7.82 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.90 | test TSS 24h 0.6721; 17,457 campioni |
| ✅ | P5.def_all22 | 4.31 | 22 feature, test TSS 24h **0.7962** |
| ✅ | P7.reproduce | 2.02 | dataset e metriche identici (diff. max 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, re-import saltati 6, import demo rifiutato |
| ✅ | P10.gui_pages | 0.11 | 11 pagine, 0 eccezioni; box d'errore in `compare` |
| ✅ | P1.package_tests | 0.09 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.11 | 7 test, 0 falliti (125.5 s) |
| ✅ | P6.lstm | 18.09 | test TSS 24h 0.5002 (val 0.6062) |
| ✅ | P6.inceptiontime | 2.61 | test TSS 24h 0.5063 (val 0.6144) |
| ✅ | P6.transformer | 7.72 | test TSS 24h 0.5213 (val 0.6363) |
| ✅ | P6.minirocket | 2.81 | test TSS 24h **0.2758** (val 0.3948) |
| ✅ | P3.update | 18.67 | GOES +224, harp_noaa +15, DEF +32,993, NRT +32,993 (su copia) |
| ✅ | P6.other_models | 14.59 | 11/11 modelli funzionanti; TSS 3h da 0.0048 a 0.4758 |
| ⚠️ | P11.inceptiontime_full | 99.40 | CV test TSS 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498 (Δ −0.067…−0.079) |
| ✅ | P12.store_unchanged | 0.01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` questa notte.

Un errore che non fa fallire nulla compare però in `logs/P10.gui_pages.log`. Durante il rendering delle pagine Streamlit compare questo traceback, che Streamlit recupera da solo con una conversione automatica:

```
pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
 'Conversion failed for column trn-20261209-201542-3c64 with type object')
```

La colonna ha il nome di un artefatto di training e mescola valori di tipo diverso: una lista di finestre accanto a interi. È quindi probabile che si tratti della tabella di diff delle configurazioni, `pd.DataFrame(c.pipeline.diff(...))`, mostrata in `app/views/experiments.py:151` o `app/views/models.py:175`. Dai log non si capisce quale delle due pagine l'abbia prodotta.

Possibile correzione: convertire in stringa i valori del diff prima di `st.dataframe`.

Per riprodurre: `NIGHTLY_ONLY=P10.gui_pages scripts/nightly/run.sh` (serve un workspace con almeno due training).

## 4. Criticità e avvertimenti

**Warn**
- **P2.sharp**: l'ultimo record NRT è del 2026-11-11 (27 giorni fa, soglia 7 giorni in `campaign.py:296`). L'ultimo record DEF è del 2026-10-06 (63 giorni fa). Per DEF la soglia è 90 giorni, quindi DEF andrà in warn anche lui dal **2027-01-04 circa** se lo store non viene aggiornato. P3.update dimostra che l'aggiornamento funziona, ma lavora su una copia (`/nightly/store_copy`): lo store vero resta fermo.
- **P2.goes**: l'ultimo evento GOES è del 2026-11-10 (28 giorni fa). Stessa causa.
- **P11.inceptiontime_full**: la CV test TSS è sotto il riferimento (`REFERENCE_INCEPTIONTIME_TEST_TSS`, `campaign.py:52`) di 0.067–0.079. I delta sono identici in tutte le notti dal 2026-11-25. È quindi uno scarto sistematico e deterministico, non una regressione. Va deciso se correggere il riferimento o indagare la differenza rispetto all'esperimento originale. Durata: 99.4 min contro una stima di 360.

**Cose sospette nei test passati**
- **P5.def_all22**: TSS 24h 0.7962 contro 0.5793 dello stesso setup con le 17 feature "pulite" (+0.22). Il salto è stabile tra le notti, ma è grande. Conviene verificare se qualche keyword esclusa da `CLEAN_FEATURES` introduce leakage.
- **P6.minirocket**: TSS 0.2758, molto sotto gli altri modelli deep (~0.50–0.52). Varia molto da notte a notte (0.2213–0.388 dal 2026-11-26) a parità di commit, quindi non è deterministico. Anche ROCKET (0.0314) e Autoformer (0.0048) in P6.other_models sono vicini a zero. Con 1 epoca e 1 fold era in parte prevedibile.
- **Durata di P5.def_xgb**: 7.82 min contro 2.76 della notte prima. La differenza sta tutta nello split: `split_min` 5.6 contro 0.6. Anche **P6.other_models** passa da 9.62 a 14.59 min, e Reformer da 0.6 a 5.6 min. In entrambi i casi la crescita è di circa **+5.0 min**, e lo stesso andamento a due livelli si vede in notti precedenti (def_xgb a 7.82 il 2026-11-25 e il 2026-12-04). Potrebbe trattarsi di un'attesa o di un timeout di circa 5 min. La causa non si ricava dai file.
- **P3.update**: gli incrementi DEF e NRT sono identici (+32,993 ciascuno). Nelle notti precedenti erano sempre diversi (ad es. il 2026-12-08 erano +31,792 / +31,287). Le righe scaricate nel log non spiegano la coincidenza. Va controllato. Il log riporta anche `GOES 2026: direct FTP failed (TimeoutError: timed out)`, con fallback via urllib riuscito.
- **Spazio su disco**: 24.5 GB liberi, cioè −2.6 GB in una notte e circa −1.4 GB/notte dal 2026-11-27 (41.2 GB). Il bundle P8 da solo pesa 962.7 MB. A questo ritmo il disco si esaurirebbe in circa 2–3 settimane.
- **Qualità dei dati**: DEF ha 268,247 record con patch vuota e `LAT_MIN` nullo al 4.77%; NRT ha 0 per entrambi. Nel dataset la frazione di NaN è 20.6% (DEF) e 30.7% (NRT). La pagina `compare` mostra un box d'errore ("comparison NOT valid"), ma è il comportamento atteso quando si confrontano split diversi.

## 5. Confronto con le notti precedenti

Il confronto è fatto con il 2026-12-08 e, per i trend, con le 16 run dal 2026-11-25.

- **Cambi di stato**: nessuno rispetto al 2026-12-08, e nessuno dal 2026-11-27. In precedenza: P6.minirocket da ❌ a ✅ il 2026-11-26 (mancava `numba`); P3.update da ❌ a ✅ il 2026-11-27, insieme al passaggio del package da `984804b` a `1b8faac`.
- **TSS con variazione > 0.03**: solo P6.minirocket, da 0.388 a 0.2758 (**−0.112**); vedi sopra. Tutte le altre metriche (XGBoost, LSTM, InceptionTime, Transformer, P11) sono identiche al terzo decimale.
- **Durate cresciute oltre il 50%**:
  - P5.def_xgb: 2.76 → 7.82 min (+183%)
  - P6.other_models: 9.62 → 14.59 min (+52%)
  - P0.env (0.02 → 0.08), P2.manifest (0.01 → 0.07) e P9.validation (0.13 → 0.33): in valore assoluto sono pochi secondi.

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite` (il vecchio database) non è presente sulla macchina. È opzionale, ed è saltato in tutte le notti.
- Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato)

| dataset | righe | HARP | periodo | ultimo dato |
|---|---|---|---|---|
| sharp/DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 → 2026-10-06 | 63 gg fa |
| sharp/NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 → 2026-11-11 | 27 gg fa |
| goes/swpc_events | 33,536 (M 2,760 · X 155) | — | 2010 → 2026-11-10 | 28 gg fa |
| harp_noaa | 3,609 coppie | — | — | — |

L'aggiornamento di prova (P3.update) ha impiegato 18.7 min (1118 s). L'aggiornamento SHARP DEF ha richiesto 122 s, quello NRT 347 s.

**Tempi della pipeline** (min)

| catena | labels | dataset | split | train+inferenza |
|---|---|---|---|---|
| P5.def_xgb | 0.1 | 0.3 | 5.6 | 1.9 |
| P5.nrt_xgb | 0.2 | 0.2 | 0.6 | n.d. |
| P5.def_all22 | 0.1 | 0.6 | 1.0 | n.d. |

**Metriche dei modelli** (test TSS 24h, split DEF M+)

| modello | config | val TSS (CV) | test TSS | training |
|---|---|---|---|---|
| XGBoost (17 feat.) | completo | 0.6691 | 0.5793 | — |
| XGBoost (22 feat.) | completo | — | 0.7962 | — |
| XGBoost NRT | completo | — | 0.6721 | — |
| LSTM | 5 epoche, 2 fold | 0.6062 | 0.5002 | 17.8 min |
| InceptionTime | 5 epoche, 2 fold | 0.6144 | 0.5063 | 2.4 min |
| Transformer | 5 epoche, 2 fold | 0.6363 | 0.5213 | 7.4 min |
| MiniRocket | 5 epoche, 2 fold | 0.3948 | 0.2758 | 2.6 min |
| InceptionTime (P11) | 100 epoche, 5 fold | — | 0.4933 (CV 0.4979; rif. 0.569) | 1.65 h |

Nella tabella XGBoost e P11 riportano la TSS di inferenza. P11 riporta anche la CV media sul test.

![SHARP records per month](figures/sharp_records_per_month.png)
![GOES events per year](figures/goes_events_per_year.png)
![Labels YES rate](figures/labels_yes_rate.png)

## 8. Ambiente

- **Package** `cornerstone_db_package` `1b8faac` (HEAD di `main`, pulito). **GUI** `871c1a2` (`main`, pulito).
- Python 3.10.22, torch 2.9.1+cpu, xgboost-cpu 3.1.2, numpy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, sktime 0.39.0.
- 12 CPU, 24.6 GB RAM, **CUDA non disponibile**: tutti i training girano su CPU.
- Disco: 24.5 GB liberi (in calo, vedi §4).
- **Build dell'immagine Docker**: ok in 3 s (`cornerstone-gui:latest`, finita alle 2026-12-09T20:00:05Z). Quasi tutti i layer erano in cache. Avviso innocuo: "buildx isn't installed".
