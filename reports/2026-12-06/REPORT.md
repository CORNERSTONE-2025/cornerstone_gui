# CORNERSTONE — report della campagna notturna del 2026-12-06

## 1. Esito in breve

- **Verdetto: verde con riserve.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip. Package `1b8faac`, GUI `871c1a2` (uguali alle 9 notti precedenti).
- Il problema principale è il **data store di produzione fermo**: l'ultimo record NRT è di 24 giorni fa, l'ultimo evento GOES di 25 giorni fa, l'ultimo DEF di 60 giorni fa. Eppure l'aggiornamento incrementale funziona: su una copia `P3.update` aggiunge +30.184 righe DEF e +27.227 NRT in 10,1 min.
- Il warn di `P11.inceptiontime_full` (TSS circa 0,07 sotto il riferimento) è identico al centesimo da 12 notti, quindi non è una regressione.
- Lo spazio libero su disco scende di notte in notte: da 54 GB il 2026-11-25 a 28,5 GB stanotte.
- La campagna è finita in orario: ultimo test alle 22:45:49 (durata totale circa 2 h 46 min), con una scadenza fissata alle 06:30.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0,02 | 12 CPU, 24,6 GB RAM, CUDA no, 28,5 GB liberi |
| ✅ | P2.manifest | 0,01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0,05 | DEF 5.628.153 righe (ultimo record 60 gg fa); NRT 4.746.570 righe (24 gg fa) |
| ⚠️ | P2.goes | 0,00 | 33.536 eventi, ultimo 2026-11-10 (25 gg fa) |
| ✅ | P9.validation | 0,13 | 25/25 controlli |
| ✅ | P4.labeling | 0,50 | DEF_M 1.541 YES / 48.393; NRT_M 1.323 YES / 43.275; 4,3–5,4 s per configurazione; 0 violazioni |
| ✅ | P4.determinism | 0,18 | 43.275 righe identiche |
| ⏭️ | P4.legacy | 0,00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2,81 | test TSS 3h 0,5942 · 6h 0,5964 · 12h 0,5811 · 24h 0,5793; 21.325 campioni; leakage 0 |
| ✅ | P5.nrt_xgb | 1,95 | test TSS 24h 0,6721; 17.457 campioni; leakage 0 |
| ✅ | P5.def_all22 | 4,31 | 22 feature, test TSS 24h **0,7962** |
| ✅ | P7.reproduce | 2,02 | array del dataset identici, differenza massima delle metriche 0,0 |
| ✅ | P8.bundle | 0,07 | 6 artefatti, 962,7 MB, reimport: 6 saltati |
| ✅ | P10.gui_pages | 0,10 | 11 pagine, 0 eccezioni; un box di errore in `compare` |
| ✅ | P1.package_tests | 0,12 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0,09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2,11 | 7 test, 0 falliti (125,6 s) |
| ✅ | P6.lstm | 18,34 | test TSS 24h 0,5002 (5 epoche, 2 fold) |
| ✅ | P6.inceptiontime | 2,66 | test TSS 24h 0,5063 |
| ✅ | P6.transformer | 7,72 | test TSS 24h 0,5213 |
| ✅ | P6.minirocket | 2,81 | test TSS 24h **0,2981** |
| ✅ | P3.update | 10,10 | GOES +207, harp_noaa +15, DEF +30.184, NRT +27.227 (sulla copia) |
| ✅ | P6.other_models | 9,72 | 11/11 modelli funzionanti; test TSS 3h da 0,0048 a 0,4758 |
| ⚠️ | P11.inceptiontime_full | 99,84 | CV test TSS 3h 0,531 · 6h 0,516 · 12h 0,524 · 24h 0,498; Δ rispetto al riferimento da −0,067 a −0,079 |
| ✅ | P12.store_unchanged | 0,01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` stanotte.

## 4. Criticità e avvertimenti

**Warn**

- **P2.sharp / P2.goes — data store non aggiornato.**
  - NRT: ultimo record 2026-11-11 22:11. GOES: ultimo evento 2026-11-10 20:23.
  - DEF: ultimo record 2026-10-06, cioè 60 giorni fa. Non scatta il warn perché la soglia per DEF è 90 giorni contro 7 per NRT (`scripts/nightly/campaign.py:296`).
  - Il ritardo cresce di un giorno a notte dal 2026-11-25 (NRT allora a 13 gg).
  - `P3.update` passa dal 2026-11-27, quindi le fonti JSOC/NOAA sono raggiungibili: il problema è che l'aggiornamento gira solo sulla copia (`/nightly/store_copy`) e nessuno lo applica allo store reale.
  - Azione suggerita: lanciare l'update su `/data/datastore`.
- **P11.inceptiontime_full — TSS sotto il riferimento.**
  - Il riferimento è `REFERENCE_INCEPTIONTIME_TEST_TSS` (`campaign.py:52`: 0,610 / 0,588 / 0,590 / 0,569).
  - CV test TSS di stanotte: 0,531 / 0,516 / 0,524 / 0,498. Inference test TSS: 0,519 / 0,520 / 0,531 / 0,493.
  - Gli stessi delta compaiono identici in tutte le notti dal 2026-11-25. Il comportamento è quindi deterministico e stabile.
  - Le cause possibili sono una configurazione diversa da quella dell'esperimento di riferimento oppure un valore di riferimento non più attuale. I file non permettono di stabilire quale delle due.

**Sospetti nei test passati**

- **P5.def_all22: TSS 24h 0,7962** contro 0,5793 della stessa catena con le feature "pulite" (+0,22). Un salto così ampio aggiungendo 5 keyword merita una verifica di possibile leakage, cioè keyword che codificano informazioni sul futuro o sulla patch. Il test controlla solo che le feature siano 22 (`campaign.py:630`), non il valore del TSS.
- **P6.minirocket non è deterministico.** Con lo stesso codice il TSS 24h vale 0,2718, 0,2719, 0,2809, 0,2928, 0,2705, 0,3256, 0,2684, 0,2484, 0,2506, 0,2213 e stanotte 0,2981. Tutti gli altri modelli danno valori identici notte dopo notte. È inoltre il TSS più basso tra i modelli P6 (val 0,3655).
- **P6.other_models: TSS molto bassi** per Autoformer (0,0048), ROCKET (0,06) e LightTS (0,18). Il test usa 1 epoca e 1 fold, quindi verifica solo che i modelli girino: questi valori non misurano la qualità.
- **P10.gui_pages:**
  - La pagina `compare` mostra "comparison NOT valid — the evaluated samples differ; different inference sources; different splits". Probabilmente è il comportamento voluto quando si confrontano artefatti di split diversi, ma non è verificato.
  - Nel log (`logs/P10.gui_pages.log`) c'è un `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261206-201022-04ec`. Streamlit lo corregge da solo, quindi non è un'eccezione.
  - Dall'ordine dei timestamp il warning cade durante il rendering di `experiments`. Probabile origine: `app/views/experiments.py:151`, cioè `st.dataframe(pd.DataFrame(d))` sul diff delle configurazioni, con colonne di tipo misto. La stessa costruzione c'è in `app/views/models.py:175`.
- **P3.update:** "GOES 2026: direct FTP failed (TimeoutError: timed out)". Il fallback via urllib ha funzionato.
- **Qualità dei dati:**
  - DEF: `LAT_MIN` nullo nel 4,77% dei record, 268.247 record con patch vuota (NRT: 0).
  - GOES: 22 eventi senza picco, 1 satellite con codice `////`, 5 eventi `SDO`.
  - Dataset XGBoost: frazione di NaN pari a 0,206 per DEF e 0,307 per NRT.
- **Disco:**
  - 28,5 GB liberi secondo P0, che diventano 27 GB (87% usato) al momento della stesura del report.
  - Lo spazio libero cala in modo continuo: 54 → 42 → 41 → 37 → 36 → 32 → 31 → 31 → 30 → 30 → 29 → 28,5 GB dal 2026-11-25.
  - La sola cartella di stanotte occupa 5,8 GB (contiene `workspace/` e il bundle da 962,7 MB).
  - Conviene ripulire le cartelle delle notti vecchie.

## 5. Confronto con le notti precedenti

Notti disponibili: dal 2026-11-25 al 2026-12-05, più due run `_quick` (2026-11-25 e 2026-11-26).

- **Cambi di stato rispetto al 2026-12-05:** nessuno. Rispetto alle prime notti:
  - `P6.minirocket` è passato da fail a pass dal 2026-11-26 (il 2026-11-25 mancava `numba`).
  - `P6.other_models` è passato da warn a pass dal 2026-11-26 (ROCKET falliva).
  - `P3.update` è passato da fail a pass dal 2026-11-27 (exit code 1 il 25 e il 26 novembre).
  - `P2.goes` è in warn dal 2026-11-26.
- **TSS con variazioni superiori a 0,03:** solo `P6.minirocket`, con 24h a 0,2981 contro 0,2213 (+0,077). È coerente con la non-determinazione descritta sopra. Tutti gli altri TSS (P5, P6 lstm/inceptiontime/transformer, P11) sono identici. ROCKET in `P6.other_models` è a 0,06 contro 0,0359 (+0,024).
- **Durate cresciute oltre il 50%:** nessuna. `P3.update` è sceso da 11,81 a 10,10 min. Nelle notti precedenti oscillava tra 10,1 e 21,4 min.
- **Ora di fine:** stabile tra le 22:45 e le 23:08 in tutte le notti.

## 6. Test saltati

- `P4.legacy`: manca `/data/cornerstone.sqlite`, il database precedente, che è opzionale su questa macchina. Lo stesso skip compare in tutte le notti. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`): 49 file, 652 MB, manifest verificato e invariato a fine campagna.

| serie | righe | HARP | periodo | ultimo record |
|---|---|---|---|---|
| SHARP DEF | 5.628.153 | 8.301 (max 15222) | 2010-04-30 → 2026-10-06 | 60 gg fa |
| SHARP NRT | 4.746.570 | 10.749 (max 14198) | 2012-09-14 → 2026-11-11 | 24 gg fa |
| GOES eventi | 33.536 (C 20.647, M 2.760, X 155) | — | 2010 → 2026-11-10 | 25 gg fa |
| HARP-NOAA | 3.609 coppie | — | — | — |

**Tempi della pipeline:**
- Catena DEF XGBoost: label 0,1 · dataset 0,3 · split 0,6 · training+inference 1,9 min.
- Catena NRT: label 0,2 · dataset 0,2 · split 0,6 min.
- Labeling singolo: 4,3–5,4 s.
- Export/import del bundle: 4,1 s.
- Update incrementale: 604 s in totale (DEF 133 s, NRT 403 s).
- Training completo di InceptionTime: 1,66 h.

| modello | split / finestra | CV val TSS | test TSS (inference) |
|---|---|---|---|
| XGBoost DEF (17 feature) | 24h | 0,6691 | 0,5793 |
| XGBoost NRT | 24h | — | 0,6721 |
| XGBoost DEF (22 feature) | 24h | — | 0,7962 |
| LSTM (5 ep, 2 fold) | 24h | 0,6062 | 0,5002 |
| InceptionTime (5 ep, 2 fold) | 24h | 0,6144 | 0,5063 |
| Transformer (5 ep, 2 fold) | 24h | 0,6363 | 0,5213 |
| MiniRocket (5 ep, 2 fold) | 24h | 0,3655 | 0,2981 |
| InceptionTime completo (100 ep, 5 fold) | 24h | — | 0,4933 (CV test 0,4979) |

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Frazione di YES per label](figures/labels_yes_rate.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Package** `cornerstone_db_package`: `1b8faac4eb0e868698d394064752a31e2ad36af0` (HEAD staccato, preso da `main`, nessuna modifica locale).
- **GUI**: `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (`main`, nessuna modifica locale).
- **Software:** Python 3.10.22, torch 2.9.1+cpu, xgboost-cpu 3.1.2, numpy 2.2.6, pandas 2.3.3, sktime 0.39.0.
- **Hardware:** 12 CPU, 24,6 GB RAM, nessuna CUDA (tutti i training su CPU); 28,5 GB liberi su disco.
- **Immagine Docker:** build riuscita in 5 s (`build.json`: ok, fine 2026-12-06T20:00:07Z), quasi tutti i layer erano in cache. Unico avviso: "Docker Compose is configured to build using Bake, but buildx isn't installed". È innocuo.
