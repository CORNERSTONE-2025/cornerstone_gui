# CORNERSTONE — report della notte 2026-12-17

## 1. Esito in breve

- **Notte positiva, nessun fallimento**: 25 test → ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip. Esito identico alla notte precedente (stato di ogni test invariato dal 2026-11-27).
- **Problema principale: il data store di produzione non viene aggiornato da settimane**: ultimo record SHARP NRT 35 giorni fa (2026-11-11), ultimo evento GOES 36 giorni fa, SHARP DEF 71 giorni fa. L'aggiornamento in sé funziona (P3.update sulla copia: +49.031 righe DEF, +43.375 NRT, +273 eventi GOES).
- P11.inceptiontime_full resta sotto il riferimento di circa 0,07 TSS su tutte le finestre (valori identici ogni notte).
- La campagna è terminata alle 22:54:14 (iniziata alle 20:00:07, durata 2 h 54 min), con circa 7 h 36 min di margine rispetto alla scadenza delle 06:30. Exit code 0.

## 2. Tabella dei risultati

| | test | min | valori chiave |
|---|---|---|---|
| ✅ | P0.env | 0,02 | 12 CPU, 24,6 GB RAM, CUDA False, 21,7 GB liberi |
| ✅ | P2.manifest | 0,01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0,05 | DEF 5.628.153 righe (ultimo record 71 gg fa), NRT 4.746.570 righe (**35 gg fa**) |
| ⚠️ | P2.goes | 0,00 | 33.536 eventi, ultimo 2026-11-10 (**36 gg fa**), 3.609 coppie HARP-NOAA |
| ✅ | P9.validation | 0,13 | 25/25 controlli superati |
| ✅ | P4.labeling | 0,51 | M+: DEF 1.541 YES/48.393, NRT 1.323 YES/43.275; 4,4–5,5 s per serie; 0 violazioni |
| ✅ | P4.determinism | 0,18 | etichette identiche (43.275 righe) |
| ⏭️ | P4.legacy | 0,00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2,81 | test TSS 3h 0,5942 · 6h 0,5964 · 12h 0,5811 · 24h 0,5793; 21.325 campioni; 0 HARP condivisi |
| ✅ | P5.nrt_xgb | 1,95 | test TSS 24h 0,6721; 17.457 campioni |
| ✅ | P5.def_all22 | 4,21 | 22 feature, test TSS 24h 0,7962 |
| ✅ | P7.reproduce | 2,02 | dataset e metriche XGBoost identici (diff. max 0,0) |
| ✅ | P8.bundle | 0,07 | 6 artefatti, 962,7 MB, reimport saltati 6/6, import demo rifiutato |
| ✅ | P10.gui_pages | 0,09 | 11 pagine senza eccezioni; box di errore in `compare` |
| ✅ | P1.package_tests | 0,08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0,09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 7,09 | 7 test, 0 falliti (424,5 s) |
| ✅ | P6.lstm | 18,09 | test TSS 24h 0,5002 |
| ✅ | P6.inceptiontime | 2,56 | test TSS 24h 0,5063 |
| ✅ | P6.transformer | 7,87 | test TSS 24h 0,5213 |
| ✅ | P6.minirocket | 2,81 | test TSS 24h **0,2485** |
| ✅ | P3.update | 9,54 | exit 0; GOES +273, HARP-NOAA +30, DEF +49.031, NRT +43.375 |
| ✅ | P6.other_models | 14,63 | 11/11 modelli funzionanti |
| ⚠️ | P11.inceptiontime_full | 99,30 | CV test TSS 3h 0,531 · 6h 0,516 · 12h 0,524 · 24h 0,498 (Δ −0,067…−0,079) |
| ✅ | P12.store_unchanged | 0,00 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` stanotte. Nei log non ci sono traceback di test falliti (l'unico traceback, non bloccante, è descritto in §4).

## 4. Criticità e avvertimenti

**⚠️ P2.sharp e ⚠️ P2.goes: data store non aggiornato.** Le soglie sono in `scripts/nightly/campaign.py:296` (DEF > 90 giorni, NRT > 7 giorni) e `campaign.py:346` (GOES > 14 giorni). Dati: NRT `t_last` 2026-11-11 22:11, GOES `last_event` 2026-11-10 20:23, DEF `t_last` 2026-10-06. Il ritardo cresce di un giorno ogni notte dal 2026-11-25 (13 → 35 gg per NRT), quindi da allora `/data/datastore` non è mai stato aggiornato. Il DEF supererà la soglia di 90 giorni tra circa 19 notti (intorno al 2027-01-05) e darà un terzo warn. Visto che P3.update riesce sulla copia, basta lanciare l'aggiornamento sullo store reale (dopo aver controllato il disco, vedi sotto). Riproduzione: `NIGHTLY_ONLY=P2.sharp scripts/nightly/run.sh --quick` (oppure `P2.goes`).

**⚠️ P11.inceptiontime_full: sotto il riferimento.** Il riferimento è `REFERENCE_INCEPTIONTIME_TEST_TSS` (`campaign.py:52`, esperimento GUI del 2026-11-12 sullo store del 2026-11-12), con soglia |Δ| > 0,05 (`campaign.py:857`). I Δ sono −0,079 (3h), −0,072 (6h), −0,067 (12h), −0,071 (24h), uguali al millesimo in tutte le notti dal 2026-11-25. Si tratta quindi di uno scarto sistematico e deterministico, non di una regressione recente. La causa non si ricava dai file. Ipotesi da verificare: configurazione diversa tra `DEFAULT_TRAINING_CONFIG` e l'esperimento di riferimento, oppure split diverso (P11 usa lo split di P5.def_xgb). C'è anche un'incongruenza: il piano stima "~6 h on CPU", ma l'addestramento dura 1,65 h. Con i file disponibili non si può stabilire se siano state eseguite tutte le 100 epoche (es. early stopping). Riproduzione: `NIGHTLY_ONLY=P11.inceptiontime_full scripts/nightly/run.sh` (non gira in `--quick`).

**Altri punti sospetti nei test passati:**
- **Spazio disco in calo costante**: 53,9 GB liberi il 2026-11-25, 31,2 GB il 2026-12-01, 22,3 GB il 2026-12-16, **21,7 GB** stanotte (circa −0,6 GB per notte nell'ultima settimana). Un solo bundle P8 occupa 962,7 MB. Conviene controllare cosa si accumula (workspace e cache delle notti precedenti) prima di aggiornare lo store.
- **P5.def_all22**: TSS 24h 0,7962, cioè +0,22 rispetto a 0,5793 con le feature "clean" sullo stesso split. Un salto così grande con le 22 keyword complete merita un controllo per possibile leakage, per esempio da feature legate alla posizione o alla dimensione della patch.
- **MINIROCKET** (0,2485) e soprattutto **ROCKET** (0,0374), **Autoformer** (0,0048) e **LightTS** (0,1836) sono molto sotto gli altri modelli. Per P6.other_models è atteso (1 epoca, 1 fold), ma Autoformer vale 0,0048 tutte le notti, il che fa pensare a un modello quasi costante. MINIROCKET e ROCKET **non sono deterministici**: nelle notti precedenti variavano tra 0,21 e 0,39 e tra −0,0007 e 0,124, mentre tutti gli altri modelli danno valori identici ogni notte. Probabilmente manca un seed fisso nei trasformatori sktime.
- **P10.gui_pages**: la pagina `compare` mostra un box di errore ("comparison NOT valid — the evaluated samples differ; different inference sources; different splits"), lo stesso delle notti precedenti. È verosimilmente l'esito atteso del confronto tra artefatti diversi. Nel log `logs/P10.gui_pages.log` c'è inoltre un traceback non bloccante: `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 ... column trn-20261217-201015-3e6c`. Streamlit ha corretto in automatico i tipi. La causa probabile è una tabella con colonne intestate agli id degli artefatti e valori di tipo misto, come il diff di configurazione in `app/views/experiments.py:151` (`pd.DataFrame(c.pipeline.diff(aid, other))`). Si risolve convertendo i valori in stringa prima di `st.dataframe`.
- **P3.update**: anche stanotte `GOES 2026: direct FTP failed (TimeoutError: timed out)` e fallback via urllib riuscito.
- **Dati**: DEF ha 268.247 record con patch vuota (LAT_MIN nullo nel 4,77%); in GOES ci sono 22 eventi senza picco, 1 evento con satellite `////` e 5 con `SDO`. Sono valori costanti nel tempo, solo da tenere presenti.

## 5. Confronto con le notti precedenti

Sono presenti 24 run precedenti, dal 2026-11-25 al 2026-12-16, più due `_quick`. Il confronto principale è con il 2026-12-16. Commit identici (pacchetto `1b8faac`, GUI `871c1a2`) dal 2026-11-27.

- **Cambi di stato**: nessuno rispetto al 2026-12-16. I fallimenti del 2026-11-25/26 (MINIROCKET senza `numba`, P3.update con exit code 1) sono risolti dal 2026-11-27.
- **Metriche con |Δ| > 0,03 TSS**: solo ROCKET in P6.other_models, da 0,0778 a 0,0374 (−0,040). Rientra però nella variabilità storica di questo modello, che non è deterministico. MINIROCKET va da 0,2563 a 0,2485 (−0,008). Tutte le altre metriche sono identiche alla quarta cifra.
- **Durate aumentate oltre il 50%**:
  - P1.gui_integration: da 2,05 a **7,09 min** (+246%). Pesa `test_pipeline_outputs`, con 359 s. È successo anche il 2026-12-10 (7,01 min); in tutte le altre notti la durata è stata di circa 2,1 min. È un fenomeno intermittente, forse dovuto a contesa sulla CPU.
  - P6.other_models: da 9,62 a **14,63 min** (+52%), perché Autoformer passa da 0,6 a 5,6 min. Era già successo il 2026-11-25 e il 2026-11-27, anche questo in modo intermittente.
- **Durate diminuite** (le anomalie stavano nella notte precedente): P5.nrt_xgb da 6,91 a 1,95 min (lo split era durato 5,6 min il 2026-12-16 e il 2026-12-09), P6.inceptiontime da 7,67 a 2,56 min.

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite not present on this machine (the former database is optional)`. Il vecchio database non è disponibile su questa macchina (`legacy_sqlite: false` in P0.env). Viene saltato in tutte le notti.
- Nessun test saltato per scadenza: la campagna non è in modalità quick e P11 è stato eseguito.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato):

| serie | righe | HARP | intervallo | giorni dall'ultimo record |
|---|---|---|---|---|
| SHARP DEF | 5.628.153 | 8.301 (max 15222) | 2010-04-30 → 2026-10-06 | 71 |
| SHARP NRT | 4.746.570 | 10.749 (max 14198) | 2012-09-14 → 2026-11-11 | 35 |
| GOES eventi | 33.536 (C 20.647, M 2.760, X 155) | — | 2010 → 2026-11-10 | 36 |
| HARP-NOAA | 3.609 coppie | — | — | — |

**Tempi della pipeline** (min):

| catena | etichette | dataset | split | training+inferenza | totale |
|---|---|---|---|---|---|
| P5.def_xgb (DEF M+, 17 feature) | 0,1 | 0,3 | 0,6 | 1,9 | 2,81 |
| P5.nrt_xgb (NRT M+) | 0,2 | 0,2 | 0,6 | n.d. | 1,95 |
| P5.def_all22 (22 feature) | 0,1 | 0,6 | 1,0 | n.d. | 4,21 |

Etichettatura per serie e classe: 4,4–5,5 s. Aggiornamento incrementale: 571 s in totale (DEF 125 s, NRT 378 s). Bundle: export e import di 962,7 MB in 3,7 s.

**Metriche dei modelli** (split DEF M+, test TSS di inferenza):

| modello | config | finestre | CV val TSS | test TSS | min |
|---|---|---|---|---|---|
| XGBoost | 5 fold | 3h/6h/12h/24h | 0,668/0,668/0,666/0,669 | 0,594/0,596/0,581/0,579 | 2,8 |
| XGBoost NRT | 5 fold | 24h | — | 0,672 | 2,0 |
| XGBoost 22 feature | — | 24h | — | 0,796 | 4,2 |
| LSTM | 5 ep., 2 fold | 24h | 0,606 | 0,500 | 18,1 |
| InceptionTime | 5 ep., 2 fold | 24h | 0,614 | 0,506 | 2,6 |
| Transformer | 5 ep., 2 fold | 24h | 0,636 | 0,521 | 7,9 |
| MiniRocket | 5 ep., 2 fold | 24h | 0,374 | 0,249 | 2,8 |
| InceptionTime full | 100 ep., 5 fold | 3h/6h/12h/24h | — | 0,519/0,520/0,531/0,493 (CV test 0,531/0,516/0,524/0,498) | 99,3 |

Altri modelli (1 epoca, 1 fold, 3h, test TSS): Informer 0,476 · Reformer 0,469 · Pyraformer 0,462 · TimesNet 0,457 · Nonstationary_Transformer 0,443 · DLinear 0,368 · FEDformer 0,339 · ONEFITSALL 0,240 · LightTS 0,184 · ROCKET 0,037 · Autoformer 0,005.

![SHARP records per month](figures/sharp_records_per_month.png)
![GOES events per year](figures/goes_events_per_year.png)
![Labels YES rate](figures/labels_yes_rate.png)

## 8. Ambiente

- **Pacchetto** `cornerstone_db_package` `1b8faac4eb0e` (main, non modificato). **GUI** `cornerstone_gui` `871c1a2c3917` (main, non modificata). Commit invariati dal 2026-11-27: non sono arrivate modifiche al codice nelle ultime 3 settimane.
- **Hardware**: 12 CPU, 24,6 GB RAM, CUDA non disponibile (torch 2.9.1+cpu; `cupy-cuda12x` installato ma inutilizzato), 21,7 GB liberi su disco.
- **Software**: Python 3.10.22, numpy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0, h5py 3.15.1, clearml 2.0.2.
- **Build dell'immagine Docker**: `ok: true`, 4 s, completata alle 20:00:06. Quasi tutti i layer erano in cache. Il pacchetto è stato preso da GitHub `main` @ `1b8faac`. Avviso non bloccante: `Docker Compose is configured to build using Bake, but buildx isn't installed`.
- **Nota operativa** (`report.log`): l'autenticazione usata dal job del report del mattino scade tra il 2026-12-20 e il 2026-12-23. Senza rinnovo (`claude auth login`, oppure `claude setup-token` per i job non presidiati) i prossimi report non verranno generati.
