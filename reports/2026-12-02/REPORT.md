# CORNERSTONE — rapporto della notte 2026-12-02

## 1. Esito in breve

- **Verdetto: notte verde, nessun fallimento.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip. Il risultato è identico alle notti dal 2026-11-27 in poi.
- Gli avvertimenti sono gli stessi delle notti precedenti: data store fermo (ultimo record NRT di 20 giorni fa, ultimo evento GOES di 21 giorni fa) e P11.inceptiontime_full con test TSS sotto il riferimento di 0.067–0.079.
- Il segnale nuovo più rilevante: **P3.update è durato 21.4 min contro i 10.1 min della notte prima (+112%)**. In più lo spazio libero su disco continua a calare: da 53.9 GB il 25/11 a 30.6 GB stanotte, e alle 06:30 `df` ne mostrava 28 GB (disco all'86%).
- La campagna è finita **in tempo**: inizio 20:00:07, fine 23:02:41, scadenza 06:30, exit code 0.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA False, 30.6 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 56 giorni fa); NRT 4,746,570 righe (ultimo record **20 giorni fa**) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi, ultimo il 2026-11-10 (**21 giorni fa**) |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.50 | M+: DEF 1,541 YES/48,393; NRT 1,323 YES/43,275; 4–5 s per etichettatura |
| ✅ | P4.determinism | 0.18 | 43,275 righe identiche |
| ⏭️ | P4.legacy | 0.00 | manca `/data/cornerstone.sqlite` |
| ✅ | P5.def_xgb | 2.76 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.6721; 17,457 campioni |
| ✅ | P5.def_all22 | 4.31 | 22 feature, test TSS 24h 0.7962 |
| ✅ | P7.reproduce | 2.02 | dataset e metriche identici (differenza max 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, reimport: 6 saltati |
| ✅ | P10.gui_pages | 0.10 | 11 pagine, 0 eccezioni; box di errore in `compare` |
| ✅ | P1.package_tests | 0.19 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.11 | 7 test, 0 falliti (125.5 s) |
| ✅ | P6.lstm | 18.19 | test TSS 24h 0.5002 (5 epoche, 2 fold) |
| ✅ | P6.inceptiontime | 2.66 | test TSS 24h 0.5063 |
| ✅ | P6.transformer | 7.62 | test TSS 24h 0.5213 |
| ✅ | P6.minirocket | 2.81 | test TSS 24h **0.2684** |
| ✅ | P3.update | **21.44** | +170 GOES, +14 HARP-NOAA, +27,751 DEF, +21,820 NRT; exit 0 |
| ✅ | P6.other_models | 14.69 | 11/11 modelli funzionano, 0 falliscono |
| ⚠️ | P11.inceptiontime_full | 100.65 | CV test TSS 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498 (Δ −0.067…−0.079) |
| ✅ | P12.store_unchanged | 0.01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` questa notte.

## 4. Criticità e avvertimenti

**Avvertimenti (`warn`)**
- **P2.sharp / P2.goes: lo store non viene aggiornato.** NRT `t_last` = 2026-11-11 22:11, GOES `last_event` = 2026-11-10 20:23, DEF `t_last` = 2026-10-06. Per DEF, 56 giorni restano sotto la soglia di 90 giorni (`campaign.py:296`). Lo stesso avviso compare tutte le notti e il ritardo cresce di 1 giorno a notte (NRT: 13 giorni il 25/11, 20 oggi). L'aggiornamento in sé funziona: P3.update, eseguito su una copia dello store, scarica regolarmente i nuovi dati. Il problema è quindi soltanto che nessuno aggiorna lo store vero (`/data/datastore`).
- **P11.inceptiontime_full: TSS sotto il riferimento.** Il riferimento (`REFERENCE_INCEPTIONTIME_TEST_TSS`, `campaign.py:52`) viene da un esperimento GUI del 2026-11-12 con «random split»; il test invece usa lo split di `def_chain` (`campaign.py:850-852`). I delta sono identici al millesimo in tutte le notti dal 25/11. Si tratta quindi di una differenza sistematica e non di una regressione. Dai file non si capisce se dipenda dalla configurazione dello split o dal modello: conviene confrontare la configurazione dello split di P5.def_xgb con quella dell'esperimento di riferimento, oppure aggiornare il riferimento. Nota a margine: il test è stimato in circa 360 min, ma l'addestramento è durato 1.67 h.

**Altre osservazioni (test passati)**
- **P3.update è raddoppiato**: 21.4 min, contro 10.1 (01/12), 14.9 (30/11), 13.7 (29/11), 12.1 (28/11) e 17.2 (27/11). Nel log ci sono 143 s per il blocco DEF e 449 s per i blocchi NRT, ma il totale è di 1285 s. Restano circa 690 s non attribuiti: forse HARP-NOAA e GOES, dove compare `GOES 2026: direct FTP failed (TimeoutError: timed out); fetching the daily files through urllib`. Senza timestamp nel log non si può dire quale passo abbia rallentato.
- **Disco**: lo spazio libero è sceso da 53.9 → 41.8 → 41.2 → 36.8 → 36.2 → 31.8 → 31.2 → 30.6 GB (dal 25/11 al 02/12). Alle 06:30 `df` mostrava 28 GB liberi su 197 GB (86% usato). La cartella di questa notte occupa circa 5.8 GB (`workspace/` 5.3 GB, `.cache/` 526 MB). Se le cartelle delle notti precedenti hanno dimensioni simili (non l'ho verificato), sono loro la causa del calo: vanno ripulite.
- **MINIROCKET è instabile e debole**. Il test TSS 24h vale 0.2684 stanotte e 0.3256 ieri. Nelle notti precedenti: 0.2718, 0.2719, 0.2809, 0.2928, 0.2705. È l'unico modello P6 non riproducibile da una notte all'altra, nonostante il seed 42. Il suo TSS è anche circa la metà di quello degli altri modelli P6 (0.50–0.52).
- **P6.other_models**: alcuni modelli hanno un TSS di test vicino a 0 dopo 1 epoca (Autoformer 0.0048, ROCKET 0.0361, LightTS 0.1836). Per lo scopo del test (funziona/non funziona) va bene, ma quei valori non misurano la bontà dei modelli. Il TSS di ROCKET cambia ogni notte (−0.0007 ieri, 0.0843 il 28/11).
- **P5.def_all22**: con tutte le 22 keyword il TSS a 24h è 0.7962, contro 0.5793 con le feature `clean`. Lo scarto di +0.22 è stabile da una notte all'altra, ma è abbastanza grande da meritare una verifica: alcune keyword potrebbero portare informazione indebita sul futuro (leakage).
- **P5.def_xgb**: la CV dà val TSS ≈ 0.667–0.669 e test TSS ≈ 0.577–0.587. Lo scarto di circa 0.08 tra validazione e test è stabile.
- **P10.gui_pages**: nessuna eccezione, ma ci sono due segnali. (a) La pagina `compare` mostra il box «comparison NOT valid» (`app/views/compare.py:75`); è atteso, perché confronta artefatti con split diversi. (b) Il log `logs/P10.gui_pages.log` contiene un errore di serializzazione Arrow, che Streamlit ha corretto da solo:
  ```
  pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
  'Conversion failed for column trn-20261202-201018-2d00 with type object')
  ```
  Si tratta di una tabella con una colonna per artefatto e valori di tipo misto. Probabilmente è la tabella delle differenze di configurazione (`app/views/experiments.py:151` o `app/views/models.py:175`); dal log non si capisce quale pagina l'abbia prodotta. È innocuo, ma si risolve convertendo i valori in stringa prima di `st.dataframe`.
- **Qualità dei dati DEF**: `LAT_MIN` è nullo nel 4.77% dei record, con 268,247 «empty patch records» (in NRT sono 0). Nei dati GOES ci sono 22 eventi senza picco, 1 evento con satellite `////` e 5 con `SDO`. L'associazione nel labeling usa 33,525 eventi su 33,536 presenti nello store: dai file non risulta il motivo di questi 11 in meno.
- La build Docker segnala `Docker Compose is configured to build using Bake, but buildx isn't installed` (solo un warning).

## 5. Confronto con le notti precedenti

Le notti confrontate sono 2026-11-25 … 2026-12-01 (le cartelle `_quick` sono state escluse). Il riferimento principale è il 2026-12-01, che ha gli stessi commit (package `1b8faac`, GUI `871c1a2`).

- **Cambi di stato rispetto al 01/12: nessuno.** Su tutta la settimana:
  - P6.minirocket era ❌ il 25/11 (`numba` mancante) e da allora è ✅;
  - P3.update era ❌ il 25/11 e il 26/11 (exit code 1) e dal 27/11 è ✅;
  - P6.other_models era ⚠️ il 25/11 (ROCKET falliva) e da allora è ✅;
  - P2.goes era ✅ il 25/11 e dal 26/11 è ⚠️.
- **TSS cambiate di più di 0.03 rispetto al 01/12:**
  - P6.minirocket 24h: 0.3256 → 0.2684 (−0.057);
  - P6.other_models ROCKET 3h: −0.0007 → 0.0361 (+0.037);
  - tutte le altre metriche (XGBoost, LSTM, InceptionTime, Transformer, P11, altri modelli) sono identiche.
- **Durate aumentate di più del 50% rispetto al 01/12:**
  - P3.update: 10.12 → 21.44 min (+112%);
  - P6.other_models: 9.62 → 14.69 min (+53%). Pesa TimesNet, 0.7 → 5.7 min; ma TimesNet aveva già impiegato 5.7 min il 28/11, quindi la durata oscilla e non è una tendenza;
  - P1.package_tests: 0.08 → 0.19 min. In assoluto sono circa 6 s; il tempo interno di pytest è 10.0 s.

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite` non è presente sulla macchina (il database precedente è opzionale; `legacy_sqlite: false` in P0.env). Il test è stato saltato in tutte le notti. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato e invariato a fine notte)

| dataset | righe | HARP | primo | ultimo |
|---|---|---|---|---|
| sharp/DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 | 2026-10-06 |
| sharp/NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 | 2026-11-11 |
| goes/swpc_events | 33,536 | — | 2010 | 2026-11-10 |
| harp_noaa | 3,609 coppie | — | — | — |

Sulla copia dello store, l'aggiornamento di prova (P3.update) porterebbe DEF a 5,655,904 righe, NRT a 4,768,390, GOES a 33,706 eventi e HARP-NOAA a 3,623 coppie.

**Tempi dei passi della pipeline (min)**

| catena | labels | dataset | split | train+infer | totale test |
|---|---|---|---|---|---|
| P5.def_xgb | 0.1 | 0.2 | 0.6 | 1.9 | 2.76 |
| P5.nrt_xgb | 0.2 | 0.2 | 0.6 | n/d | 1.95 |
| P5.def_all22 | 0.1 | 0.6 | 1.0 | n/d | 4.31 |

Altri tempi: etichettatura singola 4.3–5.4 s; P3.update 1285 s (DEF 143 s, NRT 449 s); export del bundle 4.1 s.

**Metriche dei modelli (test TSS da inferenza, DEF M+ salvo indicazione)**

| modello | config | 3h | 6h | 12h | 24h | min |
|---|---|---|---|---|---|---|
| XGBoost (clean, 17 feat.) | P5.def_xgb | 0.5942 | 0.5964 | 0.5811 | 0.5793 | 2.8 |
| XGBoost NRT | P5.nrt_xgb | — | — | — | 0.6721 | 2.0 |
| XGBoost (all, 22 feat.) | P5.def_all22 | — | — | — | 0.7962 | 4.3 |
| LSTM | 5 ep., 2 fold | — | — | — | 0.5002 | 18.2 |
| InceptionTime | 5 ep., 2 fold | — | — | — | 0.5063 | 2.7 |
| Transformer | 5 ep., 2 fold | — | — | — | 0.5213 | 7.6 |
| MiniRocket | 5 ep., 2 fold | — | — | — | 0.2684 | 2.8 |
| InceptionTime full | 100 ep., 5 fold | 0.5194 | 0.5201 | 0.5314 | 0.4933 | 100.7 |
| riferimento P11 (CV) | — | 0.610 | 0.588 | 0.590 | 0.569 | — |

Altri modelli (P6.other_models, 1 epoca, 3h), con il TSS seguito dalla durata:

| TSS sopra 0.4 | TSS tra 0.2 e 0.4 | TSS sotto 0.2 |
|---|---|---|
| Informer 0.4758 (0.6 min) | DLinear 0.3677 (0.5 min) | LightTS 0.1836 (0.5 min) |
| Reformer 0.4689 (0.6 min) | FEDformer 0.3391 (0.7 min) | ROCKET 0.0361 (2.9 min) |
| Pyraformer 0.4619 (0.6 min) | ONEFITSALL 0.2396 (1.6 min) | Autoformer 0.0048 (0.6 min) |
| TimesNet 0.4568 (5.7 min) | | |
| Nonstationary_Transformer 0.4431 (0.6 min) | | |

Tutti i modelli P6 sono girati su CPU.

**Figure**

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Tasso di YES delle etichette](figures/labels_yes_rate.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Package** `cornerstone_db_package`: commit `1b8faac4eb0e868698d394064752a31e2ad36af0` (HEAD, non dirty). **GUI** `cornerstone_gui`: commit `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (main, non dirty). Sono gli stessi commit delle notti dal 27/11.
- **Hardware**: 12 CPU, 24.6 GB RAM, CUDA non disponibile (torch `2.9.1+cpu`). Python 3.10.22, numpy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0, h5py 3.15.1. È installato anche `cupy-cuda12x` 13.6.0, che senza GPU non viene usato.
- **Disco**: 30.6 GB liberi a inizio campagna; alle 06:30 `df` mostrava 28 GB liberi su 197 GB (86% usato).
- **Build dell'immagine** (`build.json`): `ok: true`, 4 s, terminata alle 20:00:06 UTC, immagine `cornerstone-gui:latest`. Quasi tutti i layer venivano dalla cache; il package è stato preso da GitHub `main` a `1b8faac`.
