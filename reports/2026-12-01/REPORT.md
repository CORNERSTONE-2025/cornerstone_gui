# CORNERSTONE — report della notte 2026-12-01

## 1. Esito in breve

- **Verdetto: notte verde, nessun fallimento.** ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (25 test).
- I 3 warn sono gli stessi delle notti precedenti: data store non aggiornato (NRT fermo da 19 giorni, GOES da 20) e InceptionTime completo sotto il riferimento di 0.067–0.079 TSS su tutte le finestre.
- Problema principale: il **data store di produzione non viene aggiornato dal 2026-11-11/12**, eppure `P3.update` (sulla copia) dimostra che l'aggiornamento funziona.
- Da tenere d'occhio: lo spazio libero su disco è sceso da 53.9 GB (25/11) a 31.2 GB, al limite dei 20–30 GB che secondo il piano servono a una notte.
- Orari: campagna 20:00:09 → 22:46:36 (2 h 46 min), chiusa con circa 7 h 44 min di margine sulla deadline delle 06:30. Exit code 0.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---:|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA False, 31.2 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 55 gg fa) · NRT 4,746,570 righe (ultimo record **19 gg** fa) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi, ultimo evento 2026-11-10 (**20 gg**) · 3,609 coppie HARP-NOAA |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.50 | YES M+: DEF 1,541/48,393 · NRT 1,323/43,275; 4–5 s per etichettatura; 0 violazioni |
| ✅ | P4.determinism | 0.18 | identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | manca `/data/cornerstone.sqlite` |
| ✅ | P5.def_xgb | 2.81 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.6721; 17,457 campioni |
| ✅ | P5.def_all22 | 4.31 | 22 feature, test TSS 24h **0.7962** |
| ✅ | P7.reproduce | 2.02 | dataset identico, Δ metriche max 0.0 |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, reimport saltati 6/6, import demo rifiutato |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; un box di errore in `compare` |
| ✅ | P1.package_tests | 0.08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.06 | 7 test, 0 falliti (122.5 s) |
| ✅ | P6.lstm | 18.24 | test TSS 24h 0.5002 (val 0.6062) |
| ✅ | P6.inceptiontime | 2.71 | test TSS 24h 0.5063 (val 0.6144) |
| ✅ | P6.transformer | 7.87 | test TSS 24h 0.5213 (val 0.6363) |
| ✅ | P6.minirocket | 2.91 | test TSS 24h **0.3256** (val 0.3919) |
| ✅ | P3.update | 10.12 | GOES +165, harp_noaa +14, DEF +26,785, NRT +20,667 |
| ✅ | P6.other_models | 9.62 | 11/11 modelli funzionano; test TSS 3h da −0.0007 (ROCKET) a 0.4758 (Informer) |
| ⚠️ | P11.inceptiontime_full | 100.6 | CV test TSS 3h 0.531 · 6h 0.5164 · 12h 0.5235 · 24h 0.4979 (Δ da −0.067 a −0.079) |
| ✅ | P12.store_unchanged | 0.01 | 49 file invariati |

## 3. Cosa non funziona

Stanotte **nessun test è fallito**: nessun traceback da analizzare. I log dei test con log (`logs/P*.log`) non contengono errori, salvo il caso innocuo di `P10.gui_pages` descritto al §4.

Per completezza: gli unici fallimenti della settimana risalgono al 2026-11-25 e sono stati risolti. `P6.minirocket` e ROCKET in `P6.other_models` fallivano per `ModuleNotFoundError: ... requires package 'numba'`; `P3.update` usciva con codice 1 dopo 17.9 min. Dal 2026-11-26 entrambi passano.

## 4. Criticità e avvertimenti

1. **⚠️ P2.sharp / P2.goes: data store fermo.** NRT finisce al 2026-11-11 22:11 (19 gg; la soglia è 7, `campaign.py:296`). L'ultimo evento GOES è del 2026-11-10 (20 gg; la soglia è 14, `campaign.py:346`). DEF finisce al 2026-10-06 (55 gg, sotto la soglia di 90). Il ritardo cresce di un giorno a notte (NRT 13 gg il 25/11, 19 gg oggi). L'aggiornamento invece funziona: `P3.update` sulla copia aggiunge +26,785 righe DEF e +20,667 NRT in 10.1 min. Serve quindi un aggiornamento reale dello store (dalla GUI o con `update_all`). Di conseguenza anche le etichette e i dataset di stanotte sono costruiti su dati vecchi di circa tre settimane.
2. **⚠️ P11.inceptiontime_full sotto il riferimento.** Il CV test TSS è di 0.067–0.079 sotto `REFERENCE_INCEPTIONTIME_TEST_TSS` (`campaign.py:52`, esperimento GUI del 2026-11-12). I delta sono identici a tre decimali in tutte le notti dal 25/11, quindi lo scarto è sistematico e non casuale. Il commento in `campaign.py:50-51` dice che il riferimento usa uno *split random*; dai file non si ricava quale split usi la catena `def_chain`, né se l'addestramento (1.67 h contro le ~6 h stimate) si fermi prima delle 100 epoche. Da verificare se il riferimento sia ancora confrontabile o vada ricalcolato.
3. **P5.def_all22: TSS sospettosamente alto.** Con 22 keyword la TSS 24h è 0.7962, contro 0.5793 con le 17 feature "clean" sugli stessi dati (+0.217). Un salto così ampio fa pensare a una possibile fuga di informazione (leakage) da qualche keyword. Il test controlla solo che le feature siano 22 (`campaign.py:630`), non il valore della TSS. Da indagare.
4. **MINIROCKET e ROCKET: prestazioni basse e non deterministiche.** MINIROCKET dà 0.3256 stanotte, ma nelle notti precedenti 0.2705–0.2928, cioè sotto la soglia di 0.3 che P5 usa per il warn (P6 non ha soglia). ROCKET dà −0.0007, pari al caso, e nelle notti precedenti 0.037–0.084. Anche Autoformer è vicino a zero (0.0048, stabile). LightTS (0.1836) e ONEFITSALL (0.2396) sono bassi, ma con 1 sola epoca è prevedibile.
5. **Spazio su disco.** 31.2 GB liberi. Era 53.9 GB il 25/11 e ogni notte se ne perdono da 0.5 a 4.4 GB. Il piano (`NIGHTLY_TESTS.md:117`) stima 20–30 GB per una notte completa, quindi a questo ritmo il margine si esaurisce in pochi giorni. Conviene ripulire i `workspace` delle notti vecchie (solo il bundle `P8` occupa 962.7 MB).
6. **P10.gui_pages.** La pagina `compare` mostra un box d'errore: «Window **24h**: comparison NOT valid — the evaluated samples differ; different inference sources; different splits …». È un messaggio di validazione e non un'eccezione, quindi probabilmente è atteso con gli artefatti eterogenei del workspace. Il log contiene anche un traceback `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261201-201023-420e`. Streamlit lo corregge da solo ("Applying automatic fixes"), ma rivela una colonna con tipi misti in una tabella. Dal log non si capisce con certezza quale pagina la produca.
7. **Dati.**
   - Nei dataset la quota di NaN è del 20.6% in DEF e del 30.7% in NRT.
   - DEF ha 268,247 record con patch vuota e `LAT_MIN` nullo nel 4.77% dei casi; in NRT entrambi sono 0.
   - GOES ha 22 eventi senza picco, 1 evento con satellite `////` e 5 con satellite `SDO`.
   - Durante `P3.update` l'FTP diretto di GOES è andato in timeout ed è stato usato il fallback urllib.
   - Nessun problema bloccante.
8. Il build Docker dà l'avviso `Docker Compose is configured to build using Bake, but buildx isn't installed`, innocuo.

## 5. Confronto con le notti precedenti

Notti disponibili: 2026-11-25, 26, 27, 28, 29, 30 (complete), più due `_quick` (25 e 26) che non sono confrontabili per configurazione.

- **Stati cambiati rispetto al 2026-11-30:** nessuno. Tutti i 25 test hanno lo stesso stato. Dal 25/11 sono passati a ✅ `P6.minirocket` e `P3.update` (fail → pass) e `P6.other_models` (warn → pass); `P2.goes` è passato da pass a warn il 26/11, quando il ritardo ha superato 14 gg.
- **Metriche con variazione > 0.03 TSS (rispetto al 30/11):**
  - `P6.minirocket` 24h: 0.2705 → **0.3256** (+0.055);
  - `P6.other_models` ROCKET 3h: 0.0821 → **−0.0007** (−0.083).

  Entrambi oscillano da una notte all'altra, quindi sembra rumore di un modello non deterministico più che una regressione. Tutte le altre metriche (XGBoost DEF/NRT/all22, LSTM, InceptionTime, Transformer, P11, gli altri 10 modelli) sono **identiche** a quelle del 30/11.
- **Durate cresciute > 50%:** nessuna. `P3.update` è sceso da 14.94 a 10.12 min (era 17.2 il 27/11, 12.1 il 28/11, 13.7 il 29/11). La durata complessiva della notte è stabile (2 h 46 min contro 2 h 51 min il 30/11).
- **Commit:** il pacchetto è `1b8faac` dal 27/11 (prima era `984804b`), la GUI è `871c1a2` dal 26/11 (prima era `8c2362d`). Stanotte non c'è codice nuovo, il che spiega le metriche identiche.

## 6. Test saltati

- `P4.legacy`: `/data/cornerstone.sqlite` non è presente sulla macchina (il database precedente è opzionale). È saltato in tutte le notti.
- Nessun test è stato saltato per la deadline.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, con manifest, 49 file, 652 MB):

| serie | righe | HARP | primo record | ultimo record | ritardo |
|---|---:|---:|---|---|---:|
| SHARP DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 | 2026-10-06 | 55 gg |
| SHARP NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 | 2026-11-11 | 19 gg |
| GOES eventi | 33,536 (C 20,647 · M 2,760 · X 155) | — | 2010 | 2026-11-10 | 20 gg |
| HARP-NOAA | 3,609 coppie | — | — | — | — |

**Tempi della pipeline (min):**

| catena | labels | dataset | split | train+infer | totale test |
|---|---:|---:|---:|---:|---:|
| DEF M+ XGBoost (`P5.def_xgb`) | 0.1 | 0.3 | 0.6 | 1.9 | 2.81 |
| NRT M+ XGBoost (`P5.nrt_xgb`) | 0.2 | 0.2 | 0.6 | n.d. | 1.95 |
| DEF all22 (`P5.def_all22`) | 0.1 | 0.6 | 1.0 | n.d. | 4.31 |

Etichettatura C/M/X: 4.3–5.4 s per serie. Update incrementale: 606 s (DEF 120 s, NRT 420 s).

**Metriche dei modelli (test TSS, inferenza):**

| modello | config | 3h | 6h | 12h | 24h | CV val TSS 24h |
|---|---|---:|---:|---:|---:|---:|
| XGBoost DEF | 17 feature, 5 fold | 0.5942 | 0.5964 | 0.5811 | 0.5793 | 0.6691 |
| XGBoost NRT | 17 feature, 5 fold | — | — | — | 0.6721 | — |
| XGBoost DEF all22 | 22 feature | — | — | — | 0.7962 | — |
| LSTM | 5 ep, 2 fold | — | — | — | 0.5002 | 0.6062 |
| InceptionTime | 5 ep, 2 fold | — | — | — | 0.5063 | 0.6144 |
| Transformer | 5 ep, 2 fold | — | — | — | 0.5213 | 0.6363 |
| MiniRocket | 5 ep, 2 fold | — | — | — | 0.3256 | 0.3919 |
| InceptionTime full | 100 ep, 5 fold | 0.5194 | 0.5201 | 0.5314 | 0.4933 | — |
| riferimento InceptionTime (CV test) | — | 0.610 | 0.588 | 0.590 | 0.569 | — |

Altri modelli (1 epoca, 1 fold, test TSS 3h): Informer 0.4758, Reformer 0.4689, Pyraformer 0.4619, TimesNet 0.4568, Nonstationary_Transformer 0.4431, DLinear 0.3677, FEDformer 0.3391, ONEFITSALL 0.2396, LightTS 0.1836, Autoformer 0.0048, ROCKET −0.0007.

Leakage (`P5.def_xgb`, `P5.nrt_xgb`): 0 HARP e 0 campioni condivisi tra test e train/val, 0 HARP condivisi tra train e val in ciascuno dei 5 fold.

![SHARP records per month](figures/sharp_records_per_month.png)
![GOES events per year](figures/goes_events_per_year.png)
![Labels YES rate](figures/labels_yes_rate.png)

## 8. Ambiente

- **Pacchetto** `cornerstone_db_package` `1b8faac4eb0e868698d394064752a31e2ad36af0` (main, pulito).
- **GUI** `cornerstone_gui` `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (main, pulito). `git pull`: "Already up to date".
- **Hardware:** 12 CPU, 24.6 GB RAM, CUDA non disponibile (tutti i modelli girano su `cpu`), 31.2 GB liberi su disco.
- **Software:** Python 3.10.22, numpy 2.2.6, pandas 2.3.3, h5py 3.15.1, scikit-learn 1.7.2, torch 2.9.1+cpu, xgboost-cpu 3.1.2, sktime 0.39.0, clearml 2.0.2.
- **Build dell'immagine** (`build.json`): ok in 5 s, terminata alle 2026-12-01T20:00:07Z. Il pacchetto è stato preso da GitHub `main` (`1b8faac`); quasi tutti i layer erano in cache, è stato ricostruito solo il layer `COPY` dell'app. Immagine `cornerstone-gui:latest`.
