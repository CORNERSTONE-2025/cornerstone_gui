# CORNERSTONE — report della notte 2026-12-15

## 1. Esito in breve

- **Verdetto: notte verde.** Nessun test fallito: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (25 test, modalità completa, `quick: false`).
- La campagna è durata 2 h 44 min (20:00:08 → 22:44:12), quindi è finita **ben prima della deadline** delle 06:30; exit code 0.
- I 3 warn sono gli stessi di tutte le notti dal 2026-11-27. Il più importante: **il data store non viene aggiornato da almeno 20 giorni.** L'ultimo record NRT ha 33 giorni e l'ultimo evento GOES 34. Eppure `P3.update` dimostra che l'aggiornamento funziona.
- `P11.inceptiontime_full` resta sotto il riferimento di 0.067–0.079 TSS. Lo scarto è identico ogni notte.
- Codice invariato rispetto a ieri (package `1b8faac`, GUI `871c1a2`, gli stessi dal 2026-11-27). Lo spazio libero su disco continua a calare: 22.9 GB, con soglia di warn a 20 GB.

## 2. Tabella dei risultati

| | test | min | valori chiave |
|---|---|---|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA False, 22.9 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 69 gg fa); NRT 4,746,570 righe (**33 gg fa**) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi; ultimo evento 2026-11-10 (**34 gg fa**) |
| ✅ | P9.validation | 0.12 | 25/25 controlli |
| ✅ | P4.labeling | 0.50 | DEF M 1,541 YES/48,393; NRT M 1,323 YES/43,275; 4–5 s per configurazione |
| ✅ | P4.determinism | 0.18 | identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2.86 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.6721; 17,457 campioni |
| ✅ | P5.def_all22 | 4.31 | 22 feature, test TSS 24h **0.7962** |
| ✅ | P7.reproduce | 2.02 | dataset identico, Δ metriche 0.0 |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, re-import saltato 6/6 |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni (error box in `compare`) |
| ✅ | P1.package_tests | 0.09 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.06 | 7 test, 0 falliti (122.6 s) |
| ✅ | P6.lstm | 18.34 | test TSS 24h 0.5002 (val 0.6062) |
| ✅ | P6.inceptiontime | 2.66 | test TSS 24h 0.5063 (val 0.6144) |
| ✅ | P6.transformer | 7.72 | test TSS 24h 0.5213 (val 0.6363) |
| ✅ | P6.minirocket | 2.81 | test TSS 24h **0.2217** (val 0.3714) |
| ✅ | P3.update | 9.05 | 9.0 min; DEF +46,519, NRT +42,361, GOES +264, harp_noaa +15 |
| ✅ | P6.other_models | 9.52 | 11/11 modelli funzionanti, test TSS 3h da 0.0048 a 0.4758 |
| ⚠️ | P11.inceptiontime_full | 99.54 | CV test TSS 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498 (Δ da −0.067 a −0.079) |
| ✅ | P12.store_unchanged | 0.00 | 49 file invariati |

## 3. Cosa non funziona

Questa notte non ci sono test in stato `fail`.

L'unico traceback nei log è un `pyarrow.lib.ArrowInvalid` in `logs/P10.gui_pages.log`, che Streamlit gestisce da solo (vedi §4).

## 4. Criticità e avvertimenti

**Warn**

- **P2.sharp / P2.goes: data store fermo.**
  - Le righe di SHARP DEF (5,628,153) e NRT (4,746,570) sono le stesse dal 2026-11-25. Quella notte NRT aveva 13 giorni di ritardo, ora ne ha 33. Soglia del warn: 7 giorni per NRT, 90 per DEF (`campaign.py:296`).
  - `P3.update` su una copia dello store scarica senza errori +42,361 record NRT, +46,519 DEF e +264 eventi GOES. Quindi il problema è che nessuno lancia l'aggiornamento sullo store reale, non l'aggiornamento in sé.
  - Azione: eseguire `update_all` su `/data/datastore` (o dalla GUI).
- **P11.inceptiontime_full: TSS sotto il riferimento.**
  - Lo scarto è di −0.067 (12h), −0.071 (24h), −0.079 (3h) e −0.072 (6h). Il riferimento è `REFERENCE_INCEPTIONTIME_TEST_TSS` (`campaign.py:52`), cioè l'esperimento GUI del 2026-11-12 con "random split".
  - Lo scarto è **identico al millesimo in tutte le 21 notti**: il training è deterministico, quindi non si tratta di rumore ma di una differenza sistematica.
  - Possibili cause: configurazione di split o training diversa dal riferimento, oppure riferimento non più valido. Non riesco a stabilirlo dai file, perché la strategia di split viene da `default_split_config` (`campaign.py:514`) e i file non la mostrano.
  - Durata: 99.5 min (1.65 h di training) contro i ≈360 min stimati. Dai file non si capisce se siano state completate tutte le 100 epoche o se sia intervenuto l'early stopping.

**Valori sospetti in test passati**

- **P5.def_all22: TSS 24h = 0.7962, contro 0.5793 con le 17 feature "clean" (+0.22).** Un salto così grande merita un controllo: alcune delle 5 keyword aggiunte potrebbero portare un'informazione indebita (leakage).
- **P6.minirocket: TSS 0.2217**, molto sotto gli altri modelli NN (0.50–0.52). È anche instabile da una notte all'altra: tra 0.21 e 0.39 dal 2026-11-26, a parità di codice e di dati. Il seed evidentemente non rende il modello deterministico.
- **P6.other_models: TSS molto bassi** per Autoformer (0.0048), ROCKET (0.0598), LightTS (0.1836) e ONEFITSALL (0.2396). Con 1 epoca e 1 fold il test misura solo che i modelli girano.
- **P10.gui_pages:**
  - In ogni notte compare `ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261215-201024-8aee`. È una tabella con gli id degli artefatti come colonne e valori di tipo misto.
  - La sorgente più probabile è la tabella di `pipeline.diff` in `app/views/experiments.py:151` (oppure `app/views/models.py:175`). Basterebbe convertire i valori in stringa prima di `st.dataframe`.
  - Riproduzione: `NIGHTLY_ONLY=P10.gui_pages scripts/nightly/run.sh --quick`.
  - L'error box della pagina `compare` ("comparison NOT valid…") sembra il messaggio previsto quando si confrontano split diversi.
- **Dati:**
  - DEF ha `LAT_MIN` nullo nel 4.77% dei record e 268,247 "empty patch records"; NRT ne ha 0.
  - Ci sono 22 eventi GOES senza picco, 5 con satellite `SDO` e 1 con satellite `////`.
  - In `P3.update` l'FTP diretto GOES è andato in timeout (`GOES 2026: direct FTP failed (TimeoutError: timed out)`). Il fallback via urllib ha funzionato.
- **Disco:** 22.9 GB liberi. Erano 53.9 il 2026-11-25 e 24.5 il 2026-12-09; il calo dell'ultima settimana è di circa 0.3 GB a notte. `P0.env` passa a warn sotto 20 GB (`campaign.py:225`). Ogni notte lascia una cartella con workspace e bundle (962.7 MB).
- **Job del report:** `report.log` avvisa che il login usato dal report automatico scade tra il 2026-12-20 e il 2026-12-23. Va rinnovato con `claude auth login` oppure `claude setup-token`, altrimenti i prossimi report non verranno generati.

## 5. Confronto con le notti precedenti

Ci sono 22 run precedenti (2026-11-25 → 2026-12-14, più due `_quick`). Il confronto puntuale è con il 2026-12-14.

- **Stati:** nessun cambiamento. Lo stesso schema (3 warn: P2.sharp, P2.goes, P11; 1 skip: P4.legacy) si ripete ogni notte dal 2026-11-27. Il 2026-11-25 e il 2026-11-26 avevano rispettivamente 6 e 4 warn o fail.
- **Metriche che si sono mosse di più di 0.03 TSS:**
  - P6.minirocket 24h: 0.3009 → **0.2217** (−0.079). Rientra nella sua variabilità abituale (0.21–0.39).
  - P6.other_models ROCKET 3h: 0.0143 → 0.0598 (+0.046).
  - Tutte le altre metriche (XGBoost DEF, NRT e all22, LSTM, InceptionTime, Transformer, P11, gli altri 10 modelli) sono identiche alla quarta cifra decimale.
- **Durate cresciute di più del 50%:** nessuna. `P6.other_models` è anzi scesa da 14.69 a 9.52 min, perché Nonstationary_Transformer è passato da 5.6 a 0.6 min. `P6.transformer` è passato da 7.32 a 7.72 min (+5%).

## 6. Test saltati

- **P4.legacy**: il confronto con le tabelle statiche del vecchio database è saltato perché `/data/cornerstone.sqlite` non è presente sulla macchina (anche `legacy_sqlite: false` in P0.env). Il database è opzionale.
- Nessun test è stato saltato per la deadline.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato):

| serie | righe | HARP | intervallo | ritardo |
|---|---|---|---|---|
| SHARP DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 → 2026-10-06 | 69 gg |
| SHARP NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 → 2026-11-11 | 33 gg |
| GOES eventi | 33,536 (C 20,647 · M 2,760 · X 155) | — | → 2026-11-10 | 34 gg |
| HARP–NOAA | 3,609 coppie | — | — | — |

Con `P3.update` lo store arriverebbe a DEF 5,674,672, NRT 4,788,931, GOES 33,800 e harp_noaa 3,624 righe. L'aggiornamento ha richiesto 541 s: SHARP DEF 124 s, NRT 355 s.

**Tempi della pipeline** (min):

| catena | labels | dataset | split | train+inferenza | totale |
|---|---|---|---|---|---|
| P5.def_xgb (DEF, 17 feature) | 0.1 | 0.3 | 0.6 | 1.9 | 2.86 |
| P5.nrt_xgb (NRT) | 0.2 | 0.2 | 0.6 | n.d. | 1.95 |
| P5.def_all22 (DEF, 22 feature) | 0.1 | 0.6 | 1.0 | n.d. | 4.31 |

Il solo labeling richiede 4.3–5.4 s per serie e soglia.

**Metriche dei modelli** (test TSS dell'inferenza, DEF M+ salvo indicazione):

| modello | config | 3h | 6h | 12h | 24h |
|---|---|---|---|---|---|
| XGBoost | 17 feature, 5 fold | 0.5942 | 0.5964 | 0.5811 | 0.5793 |
| XGBoost NRT | 17 feature, 5 fold | — | — | — | 0.6721 |
| XGBoost | 22 feature | — | — | — | 0.7962 |
| LSTM | 5 epoche, 2 fold | — | — | — | 0.5002 |
| InceptionTime | 5 epoche, 2 fold | — | — | — | 0.5063 |
| Transformer | 5 epoche, 2 fold | — | — | — | 0.5213 |
| MiniRocket | 5 epoche, 2 fold | — | — | — | 0.2217 |
| InceptionTime (P11) | 100 epoche, 5 fold | 0.5194 | 0.5201 | 0.5314 | 0.4933 |
| riferimento P11 (CV test) | — | 0.610 | 0.588 | 0.590 | 0.569 |

Nessuna fuga di HARP tra train/val e test in P5 (0 HARP condivisi in tutti i fold). Lo split DEF ha escluso 2,743 dei 21,325 campioni.

![Record SHARP per mese](figures/sharp_records_per_month.png)
![Quota di label YES per anno](figures/labels_yes_rate.png)
![Eventi GOES per anno e classe](figures/goes_events_per_year.png)

## 8. Ambiente

- **Package** `cornerstone_db_package` `1b8faac4eb0e868698d394064752a31e2ad36af0` (main, pulito).
- **GUI** `cornerstone_gui` `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (main, pulito).
- **Macchina:** Python 3.10.22, 12 CPU, 24.6 GB RAM, **CUDA non disponibile** (torch 2.9.1+cpu, quindi tutti i training girano su CPU), 22.9 GB liberi.
- **Pacchetti:** numpy 2.2.6, pandas 2.3.3, h5py 3.15.1, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0.
- **Build dell'immagine Docker:** ok in 5 s, terminata alle 20:00:07. Ha prodotto `cornerstone-gui:latest` (`sha256:e0feb9c4…`); quasi tutti i layer erano in cache e il package è stato preso da `main@1b8faac`. C'è un avviso innocuo: "buildx isn't installed".
