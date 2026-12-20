# CORNERSTONE — report della notte 2026-12-19

## 1. Esito in breve

- **Esito: positivo, nessun fallimento.** ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (25 test, modalità completa, `quick: false`).
- I 3 avvertimenti sono gli stessi di tutte le notti precedenti: data store non aggiornato (NRT fermo da 37 giorni, GOES da 38) e InceptionTime completo sotto il riferimento di 0.067–0.079 TSS (scarto identico ogni notte dal 2026-11-25).
- Problema più rilevante: il **data store di produzione non viene aggiornato dal 2026-11-11** circa, anche se l'aggiornamento incrementale (P3.update) funziona sulla copia.
- Da notare: P5.def_xgb e P6.inceptiontime ci hanno messo quasi 3 volte più della notte scorsa, con metriche identiche (vedi §4–5).
- La notte è finita in tempo: 20:00:06 → 22:59:21 (≈ 3 h), con la scadenza alle 06:30. Codice di uscita della campagna: 0.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA False, 20.6 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, tutti gli sha256 verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 73 g fa); NRT 4,746,570 righe (ultimo record 37 g fa) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi, ultimo il 2026-11-10 (38 g fa) |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.50 | M+: DEF 1,541 YES/48,393; NRT 1,323 YES/43,275; 4–6 s ciascuno; 0 violazioni |
| ✅ | P4.determinism | 0.18 | etichette identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 7.87 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.6721; 17,457 campioni |
| ✅ | P5.def_all22 | 4.21 | 22 feature, test TSS 24h 0.7962 |
| ✅ | P7.reproduce | 2.02 | dataset e metriche identici (differenza massima 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, 6 reimportati, 6 saltati al secondo import |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; riquadro di errore atteso in `compare` |
| ✅ | P1.package_tests | 0.08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.11 | 7 test, 0 falliti (125.5 s) |
| ✅ | P6.lstm | 18.24 | test TSS 24h 0.5002 (val CV 0.6062) |
| ✅ | P6.inceptiontime | 7.72 | test TSS 24h 0.5063 (val CV 0.6144) |
| ✅ | P6.transformer | 7.62 | test TSS 24h 0.5213 (val CV 0.6363) |
| ✅ | P6.minirocket | 2.81 | test TSS 24h 0.2569 (val CV 0.3957) |
| ✅ | P3.update | 9.83 | +286 GOES, +31 harp_noaa, +53,231 DEF, +44,456 NRT |
| ✅ | P6.other_models | 14.59 | 11/11 modelli funzionanti, test TSS 3h da 0.0048 a 0.4758 |
| ⚠️ | P11.inceptiontime_full | 99.05 | CV test TSS 3h 0.531 · 6h 0.5164 · 12h 0.5235 · 24h 0.4979; Δ rispetto al riferimento da −0.067 a −0.079 |
| ✅ | P12.store_unchanged | 0.00 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` stanotte. Non ci sono traceback di test falliti da analizzare.

## 4. Criticità e avvertimenti

**⚠️ P2.sharp / P2.goes — data store vecchio.** NRT ultimo record `2026-11-11 22:11:18` (37 giorni, la soglia è 7). DEF ultimo record `2026-10-06` (73 giorni, sotto la soglia di 90 ma vicino). Ultimo evento GOES `2026-11-10 20:23`. Il ritardo cresce di un giorno a notte (12-17: 35/36 g; 12-18: 36/37 g), quindi lo store di `/data/datastore` non viene aggiornato. L'aggiornamento in sé funziona: P3.update sulla copia ha aggiunto 53,231 record DEF e 44,456 NRT in 9.8 min. Basta quindi lanciare l'aggiornamento sullo store vero. Nel log di P3 c'è anche: `GOES 2026: direct FTP failed (TimeoutError: timed out); fetching the daily files through urllib` (il fallback ha funzionato).

**⚠️ P11.inceptiontime_full — sotto il riferimento.** CV test TSS più bassi del riferimento `REFERENCE_INCEPTIONTIME_TEST_TSS` (`scripts/nightly/campaign.py:52`: 3h 0.610, 6h 0.588, 12h 0.590, 24h 0.569) di −0.079/−0.072/−0.067/−0.071. La soglia è ±0.05 (`campaign.py:857`). Lo scarto è identico al millesimo in tutte le notti dal 2026-11-25. È quindi uno scarto sistematico e deterministico, non una regressione. Il commento a `campaign.py:50-51` dice che il riferimento viene da un esperimento GUI del 2026-11-12 con *random split*, mentre la catena notturna usa `default_split_config` (`campaign.py:513-516`). Dai file non riesco a stabilire se la strategia di split sia la stessa. Conviene verificarlo, oppure aggiornare il riferimento. Inoltre l'addestramento è durato 1.65 h contro le ~6 h stimate (360 min): probabilmente per early stopping, ma i file non lo mostrano.

**Cose sospette nei test passati:**
- **P5.def_all22: TSS 24h 0.7962**, cioè +0.22 rispetto alle 17 feature "clean" (0.5793). È un salto grande. Va controllato che le 5 keyword in più non portino informazione indiretta sull'etichetta (per esempio valori mancanti legati alla classe). Il valore è stabile nelle notti precedenti.
- **P6.minirocket: test TSS 0.2569**, circa la metà degli altri modelli NN (0.50–0.52). Varia tra le notti (12-17 0.2485, 12-18 0.2653), quindi il risultato non è deterministico.
- **P6.other_models:** Autoformer TSS 0.0048 e ROCKET 0.0755, praticamente a caso. Con 1 epoca e 1 fold può essere normale, ma va tenuto d'occhio.
- **Durate:** P5.def_xgb 7.87 min (il passo train+inference passa da 1.9 a 6.9 min) e P6.inceptiontime 7.72 min (training da 2.5 a 7.4 min). Le metriche sono identiche alla notte precedente. Questa durata "lunga" compare a intermittenza anche in passato con lo stesso commit: def_xgb ≈7.8 min il 11-25, 12-04, 12-09 e 12-13; inceptiontime ≈7.7 min il 12-16. Sembra una lentezza dell'ambiente (contesa di CPU?) più che del codice, ma dai log la causa non si può stabilire.
- **P10.gui_pages:** il log contiene un traceback `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261219-201518-b106`. Streamlit lo corregge da solo ("Applying automatic fixes"). L'origine probabile è la tabella di confronto tra configurazioni, `app/views/experiments.py:150-151` (`pd.DataFrame(c.pipeline.diff(aid, other))`, una colonna per artefatto con tipi misti). È presente in tutte le 25 notti. Il riquadro di errore in `compare` ("comparison NOT valid — the evaluated samples differ…") è il messaggio atteso quando si confrontano artefatti diversi.
- **Qualità dei dati:** DEF ha `LAT_MIN` nullo nel 4.77% dei record e 268,247 record a patch vuota (NRT: 0). I dataset hanno `nan_ratio_overall` 0.206 (DEF) e 0.307 (NRT). In GOES ci sono 22 eventi senza picco e 1 evento con satellite `////`.
- **Disco:** 20.6 GB liberi, in calo di circa 0.5 GB a notte (21.7 → 21.2 → 20.6 GB dal 12-17). Un bundle P8 pesa 962.7 MB.

## 5. Confronto con le notti precedenti

Ci sono 24 notti complete precedenti (2026-11-25 → 2026-12-18) più 2 `_quick`. Il confronto principale è con il **2026-12-18**: stesso commit del pacchetto (`1b8faac`) e della GUI (`871c1a2`).

- **Stati cambiati:** nessuno (anche il 12-18 aveva 21/3/0/1). Dal 2026-11-25, che aveva 2 fail tra cui P6.minirocket per `numba` mancante, i fail sono stati risolti.
- **Metriche spostate di più di 0.03 TSS:** solo **ROCKET** in P6.other_models, da 0.0448 a 0.0755 (+0.031). Tutte le altre metriche XGBoost, LSTM, InceptionTime, Transformer e P11 sono identiche. MiniRocket passa da 0.2653 a 0.2569 (−0.008).
- **Durate cresciute di più del 50%:**

| test | 12-18 | 12-19 | Δ |
|---|---|---|---|
| P5.def_xgb | 2.81 min | 7.87 min | +180% (intermittente, vedi §4) |
| P6.inceptiontime | 2.71 min | 7.72 min | +185% (intermittente, vedi §4) |

  Calate invece: P6.other_models da 19.7 a 14.59 min (ROCKET da 7.9 a 2.9 min).

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite not present on this machine (the former database is optional)`. Manca il vecchio database SQLite, quindi il confronto con le tabelle statiche non si può fare. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato):

| dataset | righe | HARP | periodo | età ultimo record |
|---|---|---|---|---|
| sharp/DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 → 2026-10-06 | 73 g |
| sharp/NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 → 2026-11-11 | 37 g |
| goes/swpc_events | 33,536 (C 20,647 · M 2,760 · X 155) | — | 2010 → 2026-11-10 | 38 g |
| harp_noaa | 3,609 coppie | — | — | — |

**Tempi della pipeline** (min):

| catena | labels | dataset | split | train+inference | totale |
|---|---|---|---|---|---|
| P5.def_xgb (DEF, 17 feature) | 0.1 | 0.3 | 0.6 | 6.9 | 7.87 |
| P5.nrt_xgb (NRT) | 0.2 | 0.2 | 0.6 | n.d. | 1.95 |
| P5.def_all22 (DEF, 22 feature) | 0.1 | 0.6 | 1.0 | n.d. | 4.21 |
| P3.update (JSOC/NOAA) | — | — | — | — | 9.8 (DEF 133 s, NRT 380 s) |

Etichettatura C/M/X: 4.4–5.5 s per serie e classe. Le split DEF sono senza leakage: 0 HARP condivise tra test e train/val e tra i fold.

**Metriche dei modelli** (DEF M+, split comune; TSS sul test):

| modello | config | val CV 24h | test 24h | altre finestre (test) |
|---|---|---|---|---|
| XGBoost | 100 alberi, 5 fold | 0.6691 | 0.5793 | 3h 0.5942 · 6h 0.5964 · 12h 0.5811 |
| XGBoost NRT | 5 fold | — | 0.6721 | — |
| XGBoost 22 feature | 5 fold | — | 0.7962 | — |
| LSTM | 5 epoche, 2 fold | 0.6062 | 0.5002 | — |
| InceptionTime | 5 epoche, 2 fold | 0.6144 | 0.5063 | — |
| Transformer | 5 epoche, 2 fold | 0.6363 | 0.5213 | — |
| MiniRocket | 5 epoche, 2 fold | 0.3957 | 0.2569 | — |
| InceptionTime full | 100 epoche, 5 fold | — | 0.4933 (inference) | 3h 0.5194 · 6h 0.5201 · 12h 0.5314 |

Altri modelli (1 epoca, 1 fold, 3h, test TSS): Informer 0.4758, Reformer 0.4689, Pyraformer 0.4619, TimesNet 0.4568, Nonstationary_Transformer 0.4431, DLinear 0.3677, FEDformer 0.3391, ONEFITSALL 0.2396, LightTS 0.1836, ROCKET 0.0755, Autoformer 0.0048.

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Frazione di YES delle etichette](figures/labels_yes_rate.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Pacchetto** `cornerstone_db_package` `1b8faac4eb0e868698d394064752a31e2ad36af0` (main, pulito). **GUI** `cornerstone_gui` `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (main, pulito). Entrambi invariati rispetto al 12-17 e al 12-18.
- **Hardware:** 12 CPU, 24.6 GB RAM, CUDA non disponibile (torch `2.9.1+cpu`), training su `cpu`. Disco libero 20.6 GB.
- **Software:** Python 3.10.22, numpy 2.2.6, pandas 2.3.3, h5py 3.15.1, scikit-learn 1.7.2, torch 2.9.1+cpu, xgboost-cpu 3.1.2, sktime 0.39.0, clearml 2.0.2.
- **Build dell'immagine:** `ok: true`, 3 s, finita alle 20:00:05. Immagine `cornerstone-gui:latest` costruita con il pacchetto da GitHub `main` = `1b8faac` e i livelli in cache. Avviso innocuo nel `run.log`: `Docker Compose is configured to build using Bake, but buildx isn't installed`.
- Nota da `report.log`: il login di Claude usato per il report notturno può scadere in qualsiasi momento entro il **2026-12-23**. Per i job non presidiati serve `claude setup-token`, altrimenti i prossimi report potrebbero non essere generati.
