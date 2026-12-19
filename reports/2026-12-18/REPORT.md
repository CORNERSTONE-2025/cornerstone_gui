# CORNERSTONE — rapporto della notte 2026-12-18

## 1. Esito in breve

- **Notte nel complesso buona, nessun fallimento:** ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (25 test). È lo stesso esito di tutte le notti complete dal 2026-11-27.
- **Problema principale:** il data store non è aggiornato. L'ultimo record NRT è di 36 giorni fa, l'ultimo evento GOES di 37 giorni fa. L'aggiornamento funziona: `P3.update`, su una copia, ha aggiunto 43.996 righe NRT e 51.184 DEF. Bisogna però lanciarlo sul vero store.
- **Secondo punto:** `P11.inceptiontime_full` resta sotto la TSS di riferimento di 0,067–0,079 su tutte le finestre. I delta sono identici a quelli delle notti precedenti, quindi lo scarto è sistematico e non dovuto al caso.
- **Da controllare anche se è passato:** `P5.def_all22` dà una TSS 24h di 0,7962, contro 0,5793 con le feature "clean". Lo spazio libero su disco scende ogni notte: 21,2 GB, erano 53,9 GB il 2026-11-25.
- **Tempi:** campagna iniziata alle 20:00:08 e finita alle 22:54:30, circa 7,5 h prima della scadenza delle 06:30. `campaign exit code 0`.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---:|---|
| ✅ | P0.env | 0,02 | 12 CPU, 24,6 GB RAM, CUDA False, 21,2 GB liberi |
| ✅ | P2.manifest | 0,01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0,05 | DEF 5.628.153 righe (ultimo record da 72 g); NRT 4.746.570 righe (ultimo record da 36 g) |
| ⚠️ | P2.goes | 0,00 | 33.536 eventi, ultimo il 2026-11-10 (37 g); 3.609 coppie HARP-NOAA |
| ✅ | P9.validation | 0,13 | 25/25 controlli |
| ✅ | P4.labeling | 0,50 | M+: DEF 1.541 YES/48.393, NRT 1.323 YES/43.275; ~5 s per etichettatura; 0 violazioni |
| ✅ | P4.determinism | 0,18 | identiche (43.275 righe) |
| ⏭️ | P4.legacy | 0,00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2,81 | test TSS 3h 0,5942 · 6h 0,5964 · 12h 0,5811 · 24h 0,5793; 21.325 campioni |
| ✅ | P5.nrt_xgb | 1,95 | test TSS 24h 0,6721; 17.457 campioni |
| ✅ | P5.def_all22 | 4,31 | 22 feature, test TSS 24h **0,7962** |
| ✅ | P7.reproduce | 2,02 | array del dataset identici, max Δ metriche 0,0 |
| ✅ | P8.bundle | 0,07 | 6 artefatti, 962,7 MB, reimport saltato 6/6, import demo rifiutato |
| ✅ | P10.gui_pages | 0,09 | 11 pagine, 0 eccezioni; box di errore in `compare` |
| ✅ | P1.package_tests | 0,08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0,09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2,10 | 7 test, 0 falliti (124,5 s) |
| ✅ | P6.lstm | 18,09 | test TSS 24h 0,5002 (val 0,6062) |
| ✅ | P6.inceptiontime | 2,71 | test TSS 24h 0,5063 (val 0,6144) |
| ✅ | P6.transformer | 7,72 | test TSS 24h 0,5213 (val 0,6363) |
| ✅ | P6.minirocket | 2,91 | test TSS 24h **0,2653** (val 0,3986) |
| ✅ | P3.update | 9,38 | GOES +276, harp_noaa +31, DEF +51.184, NRT +43.996 |
| ✅ | P6.other_models | 19,70 | 11/11 modelli funzionano; TSS 3h da 0,0048 a 0,4758 |
| ⚠️ | P11.inceptiontime_full | 99,45 | CV test TSS 3h 0,531 · 6h 0,516 · 12h 0,524 · 24h 0,498 (Δ da −0,067 a −0,079) |
| ✅ | P12.store_unchanged | 0,00 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in `fail` stanotte: non ci sono traceback da analizzare.

## 4. Criticità e avvertimenti

**Warn**
- **P2.sharp / P2.goes: store non aggiornato.**
  - L'ultimo record NRT è del 2026-11-11 22:11. La soglia è 7 giorni per NRT e 90 per DEF (`scripts/nightly/campaign.py:296`).
  - L'ultimo evento GOES è del 2026-11-10 20:23.
  - DEF arriva al 2026-10-06 (72 giorni). Supererà la soglia dei 90 giorni verso il 2027-01-04, e da lì scatterà anche il warn DEF.
  - Il warn NRT c'è dal 2026-11-25 (allora "13 days ago"); il ritardo cresce di un giorno a notte.
  - `P3.update` mostra che l'aggiornamento incrementale funziona (exit 0, 561 s). **Azione:** lanciare l'update sul vero store.
- **P11.inceptiontime_full: TSS sotto il riferimento.**
  - Il riferimento (`campaign.py:50-52`) è l'esperimento GUI del 2026-11-12, sullo store del 2026-11-12.
  - I delta {3h −0,079, 6h −0,072, 12h −0,067, 24h −0,071} sono identici a quelli delle notti 12-14…12-17, e il warn c'è ogni notte dal 2026-11-25.
  - Il risultato quindi è riproducibile. La differenza viene da qualcosa di diverso rispetto all'esperimento di riferimento: split (`_split_cfg`, `campaign.py:513`, con `RANDOM_STATE=42`), configurazione o versione del codice. Dai file non si capisce quale.
  - In alternativa il valore di riferimento va aggiornato.
  - Nota: l'addestramento ha richiesto 1,65 h, contro una stima di 360 min.

**Sospetti nei test passati**
- **P5.def_all22, TSS 24h 0,7962 contro 0,5793 delle 17 feature "clean" (+0,22).** È un salto molto grande. Il test controlla solo che le feature siano 22 (`campaign.py:630`), non il valore della TSS. Conviene verificare se una delle 5 keyword in più rispetto a `CLEAN_FEATURES` (`campaign.py:54`) porta informazione sul futuro (leakage). Dai file non si vede quale feature contribuisca.
- **Modelli vicini al caso:**
  - Autoformer, TSS 3h 0,0048.
  - ROCKET, TSS 3h 0,0448.
  - MiniRocket, TSS 24h 0,2653.
  - ROCKET cambia da una notte all'altra senza cambi di codice (0,0143 / 0,0598 / 0,0778 / 0,0374 / 0,0448 dal 12-14 al 12-18), e così MiniRocket (0,2217 / 0,2563 / 0,2485 / 0,2653 dal 12-15). Il seed 42 quindi non li rende deterministici.
  - Sono addestramenti brevi (1–5 epoche) e i test P6 non hanno soglie sulla TSS.
- **Scarto tra validazione e test:**
  - XGBoost DEF: CV val 0,669 contro test 0,58.
  - LSTM, InceptionTime e Transformer: circa −0,11 tra val e test.
- **Durate:**
  - `P6.other_models` ha richiesto 19,7 min, contro circa 9,5 min abituali (12-13, 12-15, 12-16). I due modelli lenti sono Informer (5,6 min contro 0,6) e ROCKET (7,9 contro 2,9).
  - Nelle notti precedenti lo stesso ritardo di circa +5 min è comparso a caso su altri test: P5.def_xgb 7,82 il 12-13; P5.nrt_xgb 6,91 e P6.inceptiontime 7,67 il 12-16; P1.gui_integration 7,09 e Autoformer 5,6 il 12-17.
  - Sembra uno stallo intermittente di circa 5 min. La causa non si ricava dai log.
- **Qualità dei dati:**
  - DEF: `LAT_MIN` nullo nel 4,77% dei record, 268.247 record con patch vuota (NRT: 0).
  - Dataset: frazione di NaN 0,206 (DEF) e 0,307 (NRT).
  - GOES: 22 eventi senza picco, 1 evento con satellite `////`, 5 con `SDO`.
  - Associazione eventi–regioni: 4.708 eventi non associati in NRT, contro 1.114 in DEF.
- **P10.gui_pages:**
  - La pagina `compare` mostra "comparison NOT valid — the evaluated samples differ; different inference sources; different splits". È probabilmente la validazione che funziona come previsto, perché confronta artefatti di catene diverse.
  - Il log contiene `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261218-201022-ce6f`. Streamlit corregge da solo, ma la tabella ha una colonna di tipo misto: non ho trovato la riga precisa in `app/views/`.
  - Lo stesso errore compare anche il 12-15, 12-16 e 12-17.
- **P3.update:** `GOES 2026: direct FTP failed (TimeoutError: timed out)`. Il fallback via urllib ha funzionato.
- **Disco:** 21,2 GB liberi; erano 53,9 GB il 11-25 e 24,1 il 12-13, cioè circa −0,5 GB a notte nell'ultima settimana. La cartella di stanotte occupa circa 5,8 GB (`workspace/` 5,3 GB, `.cache/` 526 MB). Non ho verificato quanto occupano le cartelle delle notti precedenti.

## 5. Confronto con le notti precedenti

Ci sono 23 notti complete (dal 2026-11-25) e 2 notti `_quick`. Il commit del package (`1b8faac`) e quello della GUI (`871c1a2`) sono gli stessi almeno dal 12-14.

- **Cambi di stato:** nessuno rispetto al 12-17. L'insieme warn/skip è lo stesso dal 2026-11-27.
  - Il 11-25 erano in fail `P6.minirocket` (manca `numba`) e `P3.update`; `P6.other_models` era in warn.
  - Il 11-26 era in fail `P3.update`.
  - `P2.goes` è in warn dal 11-26.
- **TSS cambiate di più di 0,03 rispetto al 12-17:** nessuna. MiniRocket +0,017, ROCKET +0,007, tutte le altre identiche.
- **Durate cresciute di più del 50% rispetto al 12-17:**
  - Come test interi, nessuna: `P6.other_models` è passato da 14,63 a 19,70 min (+35%). Rispetto al valore abituale di circa 9,5 min è però +107%.
  - Dentro `P6.other_models`: Informer da 0,6 a 5,6 min, ROCKET da 2,9 a 7,9 min.
  - `P1.gui_integration` è invece sceso da 7,09 a 2,10 min.

## 6. Test saltati

- **P4.legacy:** `/data/cornerstone.sqlite` non è presente sulla macchina. Il vecchio database è opzionale, quindi manca il confronto con le tabelle statiche (accordo atteso NRT 0,9971, DEF 0,9784, `campaign.py:53`). Il test è saltato in tutte le notti.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, manifest presente, 49 file, 652 MB):

| serie | righe | HARP | da | a | giorni dall'ultimo |
|---|---:|---:|---|---|---:|
| SHARP DEF | 5.628.153 | 8.301 | 2010-04-30 | 2026-10-06 | 72 |
| SHARP NRT | 4.746.570 | 10.749 | 2012-09-14 | 2026-11-11 | 36 |
| GOES eventi | 33.536 | — | 2010 | 2026-11-10 | 37 |

Classi GOES: C 20.647, B 9.873, M 2.760, X 155, A 101.

Dopo `P3.update` (sulla copia): DEF 5.679.337, NRT 4.790.566, GOES 33.812, harp_noaa 3.640. Tempi: blocco SHARP DEF 113 s, blocchi NRT 379 s, totale 561 s.

**Tempi della pipeline (min)**

| catena | labels | dataset | split | train+infer |
|---|---:|---:|---:|---:|
| P5.def_xgb | 0,1 | 0,3 | 0,6 | 1,9 |
| P5.nrt_xgb | 0,2 | 0,2 | 0,6 | — |
| P5.def_all22 | 0,1 | 0,6 | 1,0 | — |

L'etichettatura richiede circa 4–5 s per ciascuna combinazione serie×soglia. Il bundle DEF (962,7 MB) richiede 3,9 s.

**Metriche dei modelli (TSS sul test, inferenza)**

| modello | config | 3h | 6h | 12h | 24h |
|---|---|---:|---:|---:|---:|
| XGBoost DEF clean | 5 fold | 0,5942 | 0,5964 | 0,5811 | 0,5793 |
| XGBoost NRT clean | 5 fold | — | — | — | 0,6721 |
| XGBoost DEF all 22 | 5 fold | — | — | — | 0,7962 |
| InceptionTime full | 100 ep, 5 fold | 0,5194 | 0,5201 | 0,5314 | 0,4933 |
| riferimento InceptionTime (CV) | — | 0,610 | 0,588 | 0,590 | 0,569 |
| Transformer | 5 ep, 2 fold | — | — | — | 0,5213 |
| InceptionTime | 5 ep, 2 fold | — | — | — | 0,5063 |
| LSTM | 5 ep, 2 fold | — | — | — | 0,5002 |
| MiniRocket | 5 ep, 2 fold | — | — | — | 0,2653 |

Altri modelli, 1 epoca, TSS 3h: Informer 0,4758 · Reformer 0,4689 · Pyraformer 0,4619 · TimesNet 0,4568 · Nonstationary_Transformer 0,4431 · DLinear 0,3677 · FEDformer 0,3391 · ONEFITSALL 0,2396 · LightTS 0,1836 · ROCKET 0,0448 · Autoformer 0,0048.

![goes_events_per_year](figures/goes_events_per_year.png)
![labels_yes_rate](figures/labels_yes_rate.png)
![sharp_records_per_month](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Package** `cornerstone_db_package` `1b8faac4eb0e` (branch HEAD, pulito); **GUI** `cornerstone_gui` `871c1a2c3917` (main, pulito).
- Python 3.10.22, torch 2.9.1+cpu, xgboost-cpu 3.1.2, numpy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, sktime 0.39.0.
- 12 CPU, 24,6 GB RAM, **CUDA False** (tutti i modelli girano su CPU), 21,2 GB liberi su disco.
- **Build dell'immagine:** ok in 5 s, terminata alle 2026-12-18T20:00:07Z. Quasi tutti i layer erano in cache; il package è stato preso da `main` a `1b8faac`. Il log segnala `Docker Compose is configured to build using Bake, but buildx isn't installed`, ma è solo un avviso.
- **Da `report.log`:** il login di Claude scade tra il 2026-12-20 e il 2026-12-23. Va rinnovato (`claude auth login` o `claude setup-token`), altrimenti il rapporto automatico delle prossime notti potrebbe non essere generato.
