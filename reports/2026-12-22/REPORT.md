# CORNERSTONE — rapporto della notte 2026-12-22

## 1. Esito in breve

**Notte positiva: nessun test fallito.** 25 test: ✅ 20 pass · ⚠️ 4 warn · ❌ 0 fail · ⏭️ 1 skip.
I warn sono gli stessi delle notti precedenti: disco quasi pieno (18,9 GB liberi, in calo costante), data store fermo all'11/11 (NRT 40 giorni, GOES 41 giorni) e InceptionTime completo sotto il riferimento di circa 0,07 TSS su tutte le finestre.
Il problema più importante è **il disco**, che perde circa 0,6 GB a notte. Al secondo posto c'è il **data store non aggiornato**, anche se l'aggiornamento di prova su una copia (P3.update) funziona.
La campagna è finita alle 22:51:08, con circa 7,6 h di margine sulla scadenza delle 06:30 (exit code 0).

## 2. Tabella dei risultati

| | test | durata (min) | numeri chiave |
|---|---|---|---|
| ⚠️ | P0.env | 0,02 | 18,9 GB liberi (soglia 20 GB); 12 CPU, 24,6 GB RAM, CUDA no |
| ✅ | P2.manifest | 0,01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0,05 | DEF 5.628.153 righe (ultimo record 76 gg fa), NRT 4.746.570 righe (40 gg fa) |
| ⚠️ | P2.goes | 0,00 | 33.536 eventi, ultimo il 2026-11-10 (41 gg fa); 3.609 coppie HARP-NOAA |
| ✅ | P9.validation | 0,13 | 25/25 controlli |
| ✅ | P4.labeling | 0,51 | M+: DEF 1.541 YES/48.393, NRT 1.323 YES/43.275; 4–5 s per etichettatura; 0 violazioni |
| ✅ | P4.determinism | 0,18 | etichette identiche (43.275 righe) |
| ⏭️ | P4.legacy | 0,00 | manca `/data/cornerstone.sqlite` |
| ✅ | P5.def_xgb | 2,81 | test TSS 3h 0,594 · 6h 0,596 · 12h 0,581 · 24h 0,579; 21.325 campioni |
| ✅ | P5.nrt_xgb | 1,90 | test TSS 24h 0,672; 17.457 campioni |
| ✅ | P5.def_all22 | 4,31 | 22 feature, test TSS 24h 0,796 |
| ✅ | P7.reproduce | 2,02 | array e metriche identici (Δ max 0,0) |
| ✅ | P8.bundle | 0,07 | 6 artefatti, 962,7 MB; il secondo import salta 6/6 artefatti |
| ✅ | P10.gui_pages | 0,09 | 11 pagine senza eccezioni; un riquadro di errore in `compare` |
| ✅ | P1.package_tests | 0,08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0,09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2,11 | 7 test, 0 falliti |
| ✅ | P6.lstm | 18,19 | test TSS 24h 0,500 (val 0,606) |
| ✅ | P6.inceptiontime | 2,71 | test TSS 24h 0,506 (val 0,614) |
| ✅ | P6.transformer | 7,87 | test TSS 24h 0,521 (val 0,636) |
| ✅ | P6.minirocket | 2,81 | test TSS 24h **0,212** (val 0,403) |
| ✅ | P3.update | 15,50 | GOES +288, harp_noaa +32, DEF +59.402, NRT +45.455 righe |
| ✅ | P6.other_models | 9,07 | 11/11 modelli funzionano; TSS 3h da 0,005 a 0,476 |
| ⚠️ | P11.inceptiontime_full | 100,50 | test TSS medio CV 3h 0,531 · 6h 0,516 · 12h 0,524 · 24h 0,498 (Δ da −0,067 a −0,079) |
| ✅ | P12.store_unchanged | 0,00 | 49 file invariati |

## 3. Cosa non funziona

Nessun test ha `status: fail` stanotte, quindi non ci sono traceback di fallimento da analizzare.

## 4. Criticità e avvertimenti

**Warn**
- **P0.env — disco.** 18,9 GB liberi. Il valore scende in modo regolare: 53,9 GB il 25/11, 29,6 GB il 3/12, 24,1 GB il 13/12, 20,0 GB il 20/12, 19,4 GB il 21/12 e 18,9 GB oggi. Questa cartella della notte occupa da sola 5,8 GB, quindi probabilmente le cartelle delle notti precedenti si accumulano. Conviene ripulire le vecchie `workspace`/bundle prima che una notte si fermi per disco pieno.
- **P2.sharp / P2.goes — store non aggiornato.** NRT termina il 2026-11-11, GOES il 2026-11-10 e DEF il 2026-10-06. DEF ha 76 giorni di ritardo e per ora non va in warn perché la soglia è 90 giorni (`campaign.py:296`): passerà in warn tra circa 2 settimane. P3.update dimostra che l'aggiornamento funziona sulla copia, quindi basta lanciarlo sul vero store.
- **P11.inceptiontime_full — scostamento dal riferimento.** I Δ (−0,079 / −0,072 / −0,067 / −0,071) sono **identici, al millesimo, in tutte le notti dal 25/11**: è uno scarto sistematico e stabile, non una regressione. Il riferimento (`campaign.py:50-52`) viene da un esperimento GUI del 12/11 con "random split", fatto su uno store di quella data. Il test invece riusa lo split della catena P5.def_xgb (`campaign.py:850-852`), che è HARP-disgiunto (leakage 0 nel test). Probabilmente il confronto non è omogeneo. Va deciso se aggiornare il riferimento o allineare lo split; dai file non si può stabilire quale dei due sia corretto.

**Anomalie in test passati**
- **P5.def_all22**: con tutte le 22 keyword il test TSS a 24h è 0,796, contro 0,579 delle feature "clean". È un salto molto grande: vale la pena verificare che nel set "all" non entrino feature che anticipano l'etichetta. Il valore è uguale nelle notti precedenti.
- **P6.minirocket**: TSS 0,212, molto più basso degli altri modelli NN (circa 0,50–0,52), e varia da una notte all'altra con lo stesso codice (vedi §5).
- **P6.other_models**: Autoformer (0,0048) e ROCKET (0,0462) sono praticamente casuali. Il test però prevede 1 epoca e 1 fold, quindi verifica solo che girino.
- **P10.gui_pages**: la pagina `compare` mostra "comparison NOT valid — the evaluated samples differ…", che è plausibile visto che confronta addestramenti su split diversi. Il log `logs/P10.gui_pages.log` contiene anche un traceback non bloccante di Streamlit: `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261222-201017-0c87`. Una tabella mescola liste e interi nella stessa colonna. Streamlit la corregge da solo, ma è un difetto estetico della GUI. La pagina che lo genera non è identificabile con certezza dal log.
- **P3.update**: `GOES 2026: direct FTP failed (TimeoutError: timed out)`. Il fallback via urllib ha funzionato. La durata è salita a 15,5 min, contro 5,4 min ieri (vedi §5).
- **Dati DEF**: LAT_MIN è nullo nel 4,77% dei record e ci sono 268.247 record a patch vuota. NRT ne ha 0. Ci sono 22 eventi GOES senza picco, 1 con satellite `////` e 5 con `SDO`.
- **P11**: il test è stimato 360 min ma ne ha impiegati 100,5 (1,67 h di training su CPU), in linea con le notti precedenti.

## 5. Confronto con le notti precedenti

Ci sono 29 run precedenti (dal 2026-11-25, compresi 2 `_quick`). Codice invariato: package `1b8faac` dal 27/11, GUI `871c1a2` dal 26/11.
- **Cambi di stato rispetto al 21/12:** nessuno. Il 20/12 P3.update era ❌ fail ("update exited with code -1 after 120.0 min"); dal 21/12 è tornato ✅. Dal 27/11 al 19/12 ogni notte ha avuto un solo test non riuscito o saltato, e il 20/12 due.
- **Metriche con |Δ| > 0,03 TSS rispetto al 21/12:** solo **P6.minirocket**, da 0,2694 a 0,2123 (−0,057). Non lo considero una regressione: con lo stesso commit, dal 26/11 MINIROCKET oscilla tra 0,2106 (12/12) e 0,388 (8/12), quindi il test non è deterministico. Tutte le altre metriche (XGBoost DEF/NRT/all22, LSTM, InceptionTime, Transformer, P11) sono identiche al 21/12.
- **Durate cresciute di più del 50% rispetto al 21/12:** **P3.update**, da 5,42 a 15,5 min (+186%). Nelle notti precedenti oscillava fra 9 e 27 min e dipende dalla rete (JSOC/NOAA, FTP GOES in timeout). Le altre durate sono uguali o in calo: P5.def_all22 da 9,32 a 4,31, P1.gui_integration da 7,06 a 2,11, P6.other_models da 13,98 a 9,07.

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite not present on this machine (the former database is optional)`. È il vecchio database, che manca su questa macchina. Il motivo non è la scadenza: nessun test è stato saltato per mancanza di tempo.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato, invariato a fine notte)

| dataset | righe | periodo | HARP |
|---|---|---|---|
| sharp/DEF | 5.628.153 | 2010-04-30 → 2026-10-06 | 8.301 (max 15222) |
| sharp/NRT | 4.746.570 | 2012-09-14 → 2026-11-11 | 10.749 (max 14198) |
| goes/swpc_events | 33.536 | 2010 → 2026-11-10 | — |
| harp_noaa | 3.609 coppie | — | — |

L'aggiornamento di prova avrebbe portato DEF a 5.687.555 righe e NRT a 4.792.025 (ultimo HARP: DEF 15348, NRT 14307).

**Tempi della pipeline (min)**

| catena | etichette | dataset | split | train+inferenza | totale |
|---|---|---|---|---|---|
| P5.def_xgb | 0,1 | 0,3 | 0,6 | 1,9 | 2,81 |
| P5.nrt_xgb | 0,2 | 0,2 | 0,6 | n.d. | 1,90 |
| P5.def_all22 | 0,1 | 0,6 | 1,0 | n.d. | 4,31 |

Ogni etichettatura (P4.labeling) richiede 4,4–5,4 s. L'export del bundle impiega 3,9 s e l'update sulla copia 929 s.

**Metriche dei modelli (test TSS da inferenza)**

| modello | config | 3h | 6h | 12h | 24h |
|---|---|---|---|---|---|
| XGBoost DEF (clean) | 5 fold | 0,594 | 0,596 | 0,581 | 0,579 |
| XGBoost NRT (clean) | 5 fold | — | — | — | 0,672 |
| XGBoost DEF (all 22) | 5 fold | — | — | — | 0,796 |
| LSTM | 5 epoche, 2 fold | — | — | — | 0,500 |
| InceptionTime | 5 epoche, 2 fold | — | — | — | 0,506 |
| Transformer | 5 epoche, 2 fold | — | — | — | 0,521 |
| MiniRocket | 5 epoche, 2 fold | — | — | — | 0,212 |
| InceptionTime (P11) | 100 epoche, 5 fold | 0,519 | 0,520 | 0,531 | 0,493 |
| riferimento P11 (CV) | — | 0,610 | 0,588 | 0,590 | 0,569 |

Per XGBoost DEF la TSS media di validazione CV è circa 0,67, contro circa 0,58 sul test.

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Frazione di YES nelle etichette](figures/labels_yes_rate.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Commit:** package `cornerstone_db_package` `1b8faac` (HEAD, pulito); GUI `cornerstone_gui` `871c1a2` (main, pulito).
- **Hardware:** 12 CPU, 24,6 GB RAM, CUDA non disponibile (torch 2.9.1+cpu, quindi tutto il training è su CPU), Python 3.10.22.
- **Disco:** 18,9 GB liberi sul disco dei risultati (sotto la soglia di 20 GB).
- **Build dell'immagine:** `ok: true` in 4 s, quasi tutto da cache; package preso da `main` (`1b8faac`). C'è un avviso innocuo: "Docker Compose is configured to build using Bake, but buildx isn't installed".
- **Nota operativa:** `report.log` avvisa che la sessione di login del generatore di report "can end at any time from now until 2026-12-23". Senza rinnovo (`claude setup-token` per job non presidiati), il rapporto di domani mattina potrebbe non essere generato.
