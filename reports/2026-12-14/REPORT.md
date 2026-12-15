# CORNERSTONE — rapporto della notte 2026-12-14

## 1. Esito in breve

- **Esito: nessun guasto.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip. Stessi stati della notte precedente; non cambiano dal 2026-11-27.
- **Problema principale: il data store di produzione (`/data/datastore`) non viene aggiornato.** L'ultimo record NRT è di 32 giorni fa, l'ultimo evento GOES di 33 giorni fa, l'ultimo DEF di 68 giorni fa. L'aggiornamento incrementale funziona sulla copia (P3.update ✅, +41.325 righe NRT), quindi va solo lanciato sullo store vero.
- P11.inceptiontime_full è ancora ⚠️: test TSS 0,067–0,079 sotto il riferimento, con delta identici in tutte le notti dal 2026-11-25.
- La campagna è partita alle 20:00:07 ed è finita alle 22:49:38 (circa 2 h 50 min), con circa 7 h 40 min di margine sulla scadenza delle 06:30. Exit code 0.

## 2. Tabella dei risultati

| | test | durata (min) | valori chiave |
|---|---|---:|---|
| ✅ | P0.env | 0,02 | 12 CPU, 24,6 GB RAM, CUDA no, 23,5 GB liberi |
| ✅ | P2.manifest | 0,01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0,05 | DEF 5.628.153 righe (ultimo record 2026-10-06, 68 gg); NRT 4.746.570 righe (ultimo 2026-11-11, **32 gg**) |
| ⚠️ | P2.goes | 0,00 | 33.536 eventi, ultimo 2026-11-10 (**33 gg**); 3.609 coppie HARP-NOAA |
| ✅ | P9.validation | 0,13 | 25/25 controlli |
| ✅ | P4.labeling | 0,50 | M+: DEF 1.541 YES/48.393, NRT 1.323 YES/43.275; 4–5 s per etichettatura; 0 violazioni |
| ✅ | P4.determinism | 0,18 | identiche (43.275 righe) |
| ⏭️ | P4.legacy | 0,00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2,81 | test TSS 3h 0,594 · 6h 0,596 · 12h 0,581 · 24h 0,579; 21.325 campioni |
| ✅ | P5.nrt_xgb | 1,95 | test TSS 24h 0,672; 17.457 campioni |
| ✅ | P5.def_all22 | 4,31 | 22 feature, test TSS 24h **0,796** |
| ✅ | P7.reproduce | 2,02 | dataset e metriche identici (diff max 0,0) |
| ✅ | P8.bundle | 0,07 | 6 artifact, 962,7 MB; re-import: 6 saltati |
| ✅ | P10.gui_pages | 0,09 | 11 pagine, 0 eccezioni; box di errore in `compare` |
| ✅ | P1.package_tests | 0,08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0,09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2,09 | 7 test, 0 falliti (124 s) |
| ✅ | P6.lstm | 18,19 | test TSS 24h 0,500 (val CV 0,606) |
| ✅ | P6.inceptiontime | 2,71 | test TSS 24h 0,506 (val CV 0,614) |
| ✅ | P6.transformer | 7,32 | test TSS 24h 0,521 (val CV 0,636) |
| ✅ | P6.minirocket | 2,81 | test TSS 24h **0,301** (val CV 0,375) |
| ✅ | P3.update | 9,46 | GOES +258, harp_noaa +15, DEF +34.824, NRT +41.325 (sulla copia) |
| ✅ | P6.other_models | 14,69 | 11/11 modelli funzionano, 0 falliti |
| ⚠️ | P11.inceptiontime_full | 99,95 | test TSS CV 3h 0,531 · 6h 0,516 · 12h 0,524 · 24h 0,498 (Δ da −0,067 a −0,079) |
| ✅ | P12.store_unchanged | 0,00 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è `fail` stanotte.

## 4. Criticità e avvertimenti

**Warn**

- **P2.sharp / P2.goes: lo store non è aggiornato.** In `campaign.py:296` la soglia di freschezza è di 7 giorni per NRT e di 90 per DEF. Gli scarti crescono di 1 giorno a notte da almeno il 2026-11-25 (NRT 13 gg quel giorno, 32 gg oggi). DEF è a 68 gg, quindi supererà la soglia dei 90 gg tra circa 22 giorni e diventerà un terzo warn. P3.update mostra che l'aggiornamento dalle sorgenti funziona: va eseguito sullo store reale e poi rigenerato il manifest.
- **P11.inceptiontime_full: la TSS è sotto il riferimento.** Il riferimento è `REFERENCE_INCEPTIONTIME_TEST_TSS` (`campaign.py:52`, esperimento GUI e store del 2026-11-12). I delta sono identici al millesimo in tutte le notti dal 2026-11-25. Quindi non è una regressione: è uno scarto sistematico, dovuto alla configurazione o al riferimento. Dai file non si capisce quale delle due ipotesi sia giusta. Due cose da verificare:
  - l'addestramento dura 1,66 h, mentre `NIGHTLY_TESTS.md` stima circa 6 h. Possibili cause: early stopping, oppure epoche o budget diversi (il budget è `max(remaining_min - 20, 30)`, `campaign.py:852`);
  - la test TSS d'inferenza a 24h (0,493) è sotto quella di XGBoost a 24h (0,579).

**Sospetti, anche se il test è passato**

- **P5.def_all22: la TSS a 24h con tutte le 22 keyword è 0,796, contro 0,579 con le feature "clean".** Sono +0,22: è molto per sole 5 feature in più. Se le keyword escluse da `CLEAN_FEATURES` (`campaign.py:54`) sono state tolte perché portano informazione impropria, questo valore va letto come un possibile segnale di leakage, non come un miglioramento.
- **P6.minirocket ha una TSS molto più bassa degli altri modelli neurali** (0,301 contro 0,50–0,52) e varia molto da una notte all'altra: da 0,211 a 0,388 tra il 2026-11-26 e oggi. Gli altri tre modelli invece danno valori identici ogni notte. La pipeline di MiniRocket non è deterministica (seed non fissato?).
- **P6.other_models: TSS quasi nulla per Autoformer (0,005) e ROCKET (0,014)**, LightTS è a 0,184. Con 1 epoca su 1 fold non è necessariamente un errore, ma questi modelli non stanno imparando.
- **P6.other_models: Nonstationary_Transformer ci ha messo 5,6 min**, contro 0,6 min in tutte le 20 notti precedenti, e la TSS è invariata (0,443). La durata del test è passata da 9,62 a 14,69 min. Dai file non si ricava la causa (il codice non è cambiato).
- **Pagina GUI `compare` (P10): mostra il box "comparison NOT valid".** Il box compare perché nel workspace di test i due artifact confrontati hanno split e sorgenti diversi, quindi è probabilmente il comportamento voluto.
- **Il log `logs/P10.gui_pages.log` contiene un errore Arrow** (presente in tutte le 20 notti):
  ```
  pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
  'Conversion failed for column trn-20261214-201020-1634 with type object')
  ```
  Streamlit lo corregge da solo, ma una colonna di valori misti (lista e intero) viene visualizzata male. La causa probabile è la tabella di confronto delle configurazioni, `app/views/experiments.py:150-151` (`pd.DataFrame(c.pipeline.diff(aid, other))`, colonne intitolate con l'id dell'artifact). Andrebbe convertita la colonna in stringa. Da verificare: anche `app/views/models.py:175` usa `diff`.
- **Dati:**
  - DEF ha 268.247 record con patch vuota e il 4,77% di `LAT_MIN` nullo; NRT ha 0 e 0%.
  - I dataset HDF5 hanno NaN al 20,6% (DEF) e al 30,7% (NRT).
  - In P2.goes 22 eventi non hanno il picco, 1 evento ha satellite `////` e 5 hanno `SDO`.
- **P3.update:**
  - il download FTP diretto di GOES 2026 è andato in timeout e il codice è passato a urllib, che ha funzionato;
  - l'incremento DEF è fermo a +34.824 righe da tre notti (12, 13 e 14 dicembre): JSOC non ha pubblicato nuovi dati definitivi per quegli HARP.
- **Disco:** 23,5 GB liberi; ogni bundle P8 occupa circa 1 GB. Non è critico, ma è da tenere d'occhio.

## 5. Confronto con le notti precedenti

Il confronto è con il 2026-12-13 (stessi commit) e, per i trend, con le notti complete dal 2026-11-25 al 2026-12-13.

- **Stati:** nessun cambio. Ogni notte dal 2026-11-27 dà 21 pass / 3 warn / 0 fail / 1 skip. I fail del 2026-11-25 e del 2026-11-26 erano con commit del package diversi (`984804b`).
- **Metriche che si sono mosse di più di 0,03 TSS:** solo P6.minirocket, passato da 0,268 a 0,301 a 24h (+0,033). La variazione rientra nella sua oscillazione abituale (vedi §4).
  - ROCKET (P6.other_models) è passato da 0,044 a 0,014 (−0,030), proprio al limite.
  - Tutte le altre TSS sono identiche alla notte precedente: XGBoost DEF/NRT/all22, LSTM, InceptionTime, Transformer, P11 e gli altri 10 modelli.
- **Durate cresciute di più del 50%:** P6.other_models, da 9,62 a 14,69 min (+53%), per via di Nonstationary_Transformer (da 0,6 a 5,6 min). Nessun'altra.
  - Il passaggio di P5.def_xgb da 7,82 a 2,81 min è un calo, non un aumento.
  - P3.update (9,46 min) è nella sua variabilità abituale, tra 9,2 e 27,0 min nelle notti precedenti.

## 6. Test saltati

- **P4.legacy:** `/data/cornerstone.sqlite` (il vecchio database) non c'è su questa macchina. Il test è opzionale e viene saltato in tutte le notti. Per questo il confronto con l'accordo atteso (`LEGACY_AGREEMENT`, `campaign.py:53`) non viene mai eseguito.
- Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`): 49 file, 652 MB, manifest verificato e invariato a fine notte.

| serie | righe | HARP | intervallo | età ultimo dato |
|---|---:|---:|---|---:|
| SHARP DEF | 5.628.153 | 8.301 | 2010-04-30 → 2026-10-06 | 68 gg |
| SHARP NRT | 4.746.570 | 10.749 | 2012-09-14 → 2026-11-11 | 32 gg |
| GOES eventi | 33.536 (C 20.647, M 2.760, X 155) | — | 2010 → 2026-11-10 | 33 gg |

**Tempi dei passi della pipeline:**

| catena | labels | dataset | split | training + inferenza |
|---|---:|---:|---:|---:|
| DEF M+ (P5.def_xgb) | 0,1 min | 0,3 min | 0,6 min | 1,9 min |
| NRT M+ (P5.nrt_xgb) | 0,2 min | 0,2 min | 0,6 min | n.d. |

Altri tempi:
- etichettatura: 4–5 s per serie e classe;
- export del bundle: 3,8 s;
- update incrementale: 9,4 min (DEF 129 s, NRT 376 s).

**Metriche dei modelli** (test TSS d'inferenza, split DEF M+):

| modello | config | 3h | 6h | 12h | 24h |
|---|---|---:|---:|---:|---:|
| XGBoost (17 feature) | 5 fold | 0,594 | 0,596 | 0,581 | 0,579 |
| XGBoost NRT | 5 fold | — | — | — | 0,672 |
| XGBoost (22 feature) | 5 fold | — | — | — | 0,796 |
| LSTM | 5 ep, 2 fold | — | — | — | 0,500 |
| InceptionTime | 5 ep, 2 fold | — | — | — | 0,506 |
| Transformer | 5 ep, 2 fold | — | — | — | 0,521 |
| MiniRocket | 5 ep, 2 fold | — | — | — | 0,301 |
| InceptionTime full | 100 ep, 5 fold | 0,519 | 0,520 | 0,531 | 0,493 |
| riferimento P11 (CV test) | — | 0,610 | 0,588 | 0,590 | 0,569 |

Altri modelli, 1 epoca, a 3h:
- Informer 0,476 · Reformer 0,469 · Pyraformer 0,462 · TimesNet 0,457 · Nonstationary_Transformer 0,443
- DLinear 0,368 · FEDformer 0,339 · ONEFITSALL 0,240 · LightTS 0,184
- ROCKET 0,014 · Autoformer 0,005

Leakage tra test e train/val: 0 HARP condivisi in tutte le catene P5.

![SHARP records per month](figures/sharp_records_per_month.png)
![Share of YES labels per year](figures/labels_yes_rate.png)
![GOES events per year](figures/goes_events_per_year.png)

## 8. Ambiente

- **Package** `cornerstone_db_package`: commit `1b8faac` (HEAD, pulito), invariato dal 2026-11-27.
- **GUI**: `871c1a2` (`main`, pulito), invariato dal 2026-11-26.
- **Macchina**:
  - Python 3.10.22, 12 CPU, 24,6 GB RAM, nessuna CUDA (torch 2.9.1+cpu);
  - 23,5 GB liberi su disco;
  - numpy 2.2.6, pandas 2.3.3, xgboost-cpu 3.1.2, sktime 0.39.0.
- **Immagine Docker**: build ok in 5 s, finita alle 20:00:06 UTC (`build.json`). Quasi tutti i layer erano in cache; `main` del package è stato risolto a `1b8faac`. C'era un avviso innocuo: "buildx isn't installed".
- **Nota operativa** (`report.log`): l'accesso usato per generare questo rapporto scade tra il 2026-12-20 e il 2026-12-23. Va rinnovato con `claude auth login`, oppure va usato `claude setup-token` per i job non presidiati; altrimenti i rapporti delle notti successive potrebbero non essere generati.
