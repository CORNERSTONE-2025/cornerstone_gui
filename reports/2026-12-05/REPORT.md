# CORNERSTONE — rapporto della notte 2026-12-05

## 1. Esito in breve

- **Verdetto: verde con riserve.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip. Stessi stati della notte precedente.
- Il problema principale è il **data store fermo**: l'ultimo record NRT è del 2026-11-11 (23 giorni fa) e l'ultimo evento GOES del 2026-11-10. Sulla copia dello store `P3.update` scarica senza errori +29.584 righe DEF, +25.381 NRT e +205 eventi GOES, quindi l'aggiornamento funziona ma non è mai stato lanciato sullo store reale.
- `P11.inceptiontime_full` resta sotto il riferimento di 0,067–0,079 TSS su tutte le finestre. Lo scarto è identico, alla terza cifra, ogni notte dal 2026-11-25.
- La campagna è finita alle 22:47:17, con circa 7 h 43 min di margine sulla scadenza delle 06:30. Exit code 0.

## 2. Tabella dei risultati

| | test | durata (min) | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0,02 | 12 CPU, 24,6 GB RAM, CUDA no, 29,1 GB liberi |
| ✅ | P2.manifest | 0,01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0,05 | DEF 5.628.153 righe (ultimo record 59 giorni fa), NRT 4.746.570 righe (ultimo record 23 giorni fa) |
| ⚠️ | P2.goes | 0,00 | 33.536 eventi, ultimo 2026-11-10 (24 giorni fa), 3.609 coppie HARP-NOAA |
| ✅ | P9.validation | 0,13 | 25/25 controlli |
| ✅ | P4.labeling | 0,50 | M+: DEF 1.541 YES su 48.393, NRT 1.323 YES su 43.275; 4–5 s per etichettatura; 0 violazioni |
| ✅ | P4.determinism | 0,18 | 43.275 righe identiche |
| ⏭️ | P4.legacy | 0,00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2,81 | test TSS 3h 0,594 · 6h 0,596 · 12h 0,581 · 24h 0,579; 21.325 campioni; leakage 0 |
| ✅ | P5.nrt_xgb | 1,95 | test TSS 24h 0,672; 17.457 campioni |
| ✅ | P5.def_all22 | 4,31 | 22 feature, test TSS 24h **0,796** |
| ✅ | P7.reproduce | 2,02 | array del dataset identici, max Δ metriche = 0,0 |
| ✅ | P8.bundle | 0,07 | 6 artefatti, 962,7 MB, reimport saltati 6, import demo rifiutato |
| ✅ | P10.gui_pages | 0,09 | 11 pagine, 0 eccezioni, un box di errore in `compare` |
| ✅ | P1.package_tests | 0,09 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0,09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2,11 | 7 test, 0 falliti (125 s) |
| ✅ | P6.lstm | 18,19 | test TSS 24h 0,500 (5 epoche, 2 fold) |
| ✅ | P6.inceptiontime | 2,61 | test TSS 24h 0,506 |
| ✅ | P6.transformer | 7,72 | test TSS 24h 0,521 |
| ✅ | P6.minirocket | 2,81 | test TSS 24h **0,221** |
| ✅ | P3.update | 11,81 | GOES +205, harp_noaa +15, DEF +29.584, NRT +25.381 (sulla copia) |
| ✅ | P6.other_models | 9,62 | 11 modelli su 11 funzionanti, test TSS 3h tra 0,005 e 0,476 |
| ⚠️ | P11.inceptiontime_full | 99,90 | CV test TSS 3h 0,531 · 6h 0,516 · 12h 0,524 · 24h 0,498 (Δ tra −0,067 e −0,079) |
| ✅ | P12.store_unchanged | 0,01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail`. Nei log non compaiono traceback di test falliti.

L'unico traceback della notte è in `logs/P10.gui_pages.log`. Streamlit lo registra come avviso e corregge da solo i tipi, per questo la pagina non conta eccezioni:

```
pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
 'Conversion failed for column trn-20261205-201025-c2ca with type object')
```

- **Causa probabile:** `app/views/experiments.py:151`. Il codice esegue `st.dataframe(pd.DataFrame(d))` sul risultato di `c.pipeline.diff(aid, other)`. Ogni colonna corrisponde a un artefatto e mescola interi e liste, ad esempio le finestre. Lo deduco dall'ordine dei messaggi nel log, dove l'avviso cade dopo la quinta pagina (`experiments`), e dal nome della colonna, che è un id `trn-…`.
- **Correzione suggerita:** convertire i valori in stringa prima di costruire il dataframe.
- **Riproduzione:** `NIGHTLY_ONLY=P10.gui_pages scripts/nightly/run.sh --quick`.

## 4. Criticità e avvertimenti

**Warn**

- **P2.sharp:** l'ultimo record NRT è del 2026-11-11 22:11 (23 giorni fa, soglia 7). DEF arriva al 2026-10-06 (59 giorni, sotto la soglia di 90). Il `harp_max` dello store è 15222 per DEF e 14198 per NRT, mentre JSOC è già a 15286 e 14262 (`logs/P3.update.log`).
- **P2.goes:** l'ultimo evento è del 2026-11-10 20:23, 24 giorni fa.
- Questi due warn crescono di un giorno a notte dal 2026-11-25 e scompariranno solo aggiornando lo store reale con `update_all`. Attenzione: aggiornarlo cambierà le basi dei confronti tra notti, che oggi sono tutte sullo store del 2026-11-12.
- **P11.inceptiontime_full:** il CV test TSS è 0,07 sotto `REFERENCE_INCEPTIONTIME_TEST_TSS` (`scripts/nightly/campaign.py:52`). Lo scarto è identico ogni notte dal 2026-11-25, quindi è sistematico e non dovuto a rumore. Il commento al riferimento (`campaign.py:50`) parla di "random split", mentre il test usa lo split di `_chain_to_split` (`campaign.py:534`, configurazione predefinita, 0 HARP in comune tra test e train). La differenza di split è una spiegazione plausibile ma non verificata. Va ricontrollato il riferimento o la configurazione.
  - Riproduzione: `NIGHTLY_ONLY=P11.inceptiontime_full scripts/nightly/run.sh`. In `--quick` il test viene saltato.

**Valori sospetti nei test passati**

- **P5.def_all22:** TSS 24h 0,796 con tutte le 22 keyword, contro 0,579 con le 17 feature "clean" sullo stesso DEF. Un salto di +0,22 merita una verifica: le keyword in più potrebbero portare informazione che non dovrebbe esserci (leakage). Il test controlla solo che le feature siano 22.
- **P6.minirocket:** TSS 0,221, il valore più basso tra le notti disponibili (range 0,221–0,326 dal 2026-11-26). È l'unico modello di P6 non deterministico tra una notte e l'altra: gli altri tre ripetono il TSS alla quarta cifra.
- **P6.other_models:** Autoformer (0,005) e ROCKET (0,036) hanno un TSS praticamente nullo. LightTS è a 0,184 e ONEFITSALL a 0,240. Si tratta di smoke test a 1 epoca, quindi non è un errore, ma per ROCKET l'epoca non dovrebbe contare.
- **P10.gui_pages:** la pagina `compare` mostra "comparison NOT valid — … different splits". È un messaggio atteso sui dati e c'era già ieri. Vedi anche l'avviso Arrow nella sezione 3.
- **Dati:**
  - DEF ha `LAT_MIN` nullo nel 4,77% dei record, cioè 268.247 record con patch vuota; NRT ne ha 0.
  - GOES ha 22 eventi senza picco, 1 satellite `////` e 5 `SDO`.
  - L'associazione usa 33.525 eventi contro i 33.536 dello store. Dai file non si capisce perché ne mancano 11.
  - NaN nei dataset: 20,6% DEF, 30,7% NRT. Lo split DEF esclude 2.743 campioni su 21.325.
- **P3.update:** il download FTP diretto di GOES è andato in timeout e la campagna è ripiegata su urllib. Succede ogni notte.
- **Disco:** 29,1 GB liberi, erano 53,9 GB il 2026-11-25 e calano a ogni notte (−0,5 GB rispetto a ieri). Ogni bundle P8 occupa 962,7 MB. Dai file non si ricava cosa consumi lo spazio.
- **Durate:** `P6.lstm` (18,2 min) è il training breve più lento. `P11` ha richiesto 1,66 h contro le 6 h stimate.

## 5. Confronto con le notti precedenti

Ci sono 10 notti complete (dal 2026-11-25 al 2026-12-04) e 2 notti `_quick`. Il confronto principale è con il 2026-12-04, che usa gli stessi commit e lo stesso store.

- **Stati:** nessun cambiamento rispetto al 2026-12-04. Lo storico mostra che `P3.update` falliva il 2026-11-25 e 11-26 (exit code 1) e passa dal 2026-11-27, quando il package è passato a `1b8faac`. `P6.minirocket` falliva il 2026-11-25 perché mancava `numba`. `P2.goes` è in warn dal 2026-11-26.
- **TSS (variazioni oltre 0,03):** nessuna. MINIROCKET va da 0,2506 a 0,2213 (−0,029), appena sotto la soglia; ROCKET va da 0,0476 a 0,0359. Tutti gli altri TSS (XGBoost, LSTM, InceptionTime, Transformer, P11, other_models) sono identici.
- **Durate (crescite oltre il 50%):** nessuna. Alcuni test sono invece più rapidi:

  | test | 2026-12-04 (min) | 2026-12-05 (min) |
  |---|---|---|
  | `P5.def_xgb` | 7,82 | 2,81 |
  | `P5.def_all22` | 9,32 | 4,31 |
  | `P6.other_models` | 16,29 | 9,62 |

  In `P6.other_models` Pyraformer passa da 5,6 a 0,6 min e ONEFITSALL da 3,2 a 1,7. `P3.update` cresce da 10,9 a 11,8 min (+8%).
- **Commit:** gli stessi da 9 notti (package `1b8faac` dal 2026-11-27, GUI `871c1a2` dal 2026-11-26). La campagna sta ritestando lo stesso codice.

## 6. Test saltati

- **P4.legacy:** `/data/cornerstone.sqlite` non è presente su questa macchina. Il vecchio database è opzionale e il test viene saltato in tutte le notti. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`): 49 file, 652 MB, manifest verificato, 4 dataset. Lo store non è stato modificato dai test (P12).

| serie | righe | HARP | intervallo | giorni dall'ultimo record |
|---|---|---|---|---|
| SHARP DEF | 5.628.153 | 8.301 | 2010-04-30 → 2026-10-06 | 59 |
| SHARP NRT | 4.746.570 | 10.749 | 2012-09-14 → 2026-11-11 | 23 |
| GOES eventi | 33.536 | — | 2010 → 2026-11-10 | 24 |

Distribuzione delle classi GOES: C 20.647, B 9.873, M 2.760, X 155, A 101.

**Tempi della pipeline (min)**

| catena | labels | dataset | split | training + inferenza |
|---|---|---|---|---|
| DEF clean (17 feature) | 0,1 | 0,3 | 0,6 | 1,9 |
| NRT clean | 0,2 | 0,2 | 0,6 | non riportato (test totale 1,95) |
| DEF all (22 feature) | 0,1 | 0,6 | 1,0 | non riportato (test totale 4,31) |

Altri tempi:
- Etichettatura DEF/NRT × C/M/X: 4,4–5,4 s ciascuna.
- Aggiornamento sulla copia dello store: 707 s in totale (DEF 191 s, NRT 452 s).
- InceptionTime completo: 1,66 h.

**Metriche dei modelli (test TSS dell'inferenza)**

| modello | serie / feature | 3h | 6h | 12h | 24h |
|---|---|---|---|---|---|
| XGBoost | DEF clean | 0,594 | 0,596 | 0,581 | 0,579 |
| XGBoost | NRT clean | — | — | — | 0,672 |
| XGBoost | DEF all22 | — | — | — | 0,796 |
| LSTM (5 ep.) | DEF | — | — | — | 0,500 |
| InceptionTime (5 ep.) | DEF | — | — | — | 0,506 |
| Transformer (5 ep.) | DEF | — | — | — | 0,521 |
| MiniRocket | DEF | — | — | — | 0,221 |
| InceptionTime (100 ep., 5 fold) | DEF | 0,519 | 0,520 | 0,531 | 0,493 |
| *riferimento InceptionTime (CV)* | DEF | *0,610* | *0,588* | *0,590* | *0,569* |

Per XGBoost DEF la media della CV è 0,667–0,669 in validazione e 0,577–0,587 in test.

![Record SHARP per mese](figures/sharp_records_per_month.png)
![Eventi GOES per anno](figures/goes_events_per_year.png)
![Tasso di YES delle etichette](figures/labels_yes_rate.png)

## 8. Ambiente

- **Commit:** package `cornerstone_db_package` `1b8faac` (HEAD staccato, pulito); GUI `cornerstone_gui` `871c1a2` (main, pulito).
- **Hardware:** 12 CPU, 24,6 GB RAM, CUDA non disponibile (torch `2.9.1+cpu`, tutti i training su `cpu`). Disco: 29,1 GB liberi.
- **Software:** Python 3.10.22, numpy 2.2.6, pandas 2.3.3, h5py 3.15.1, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0.
- **Build dell'immagine:** `ok` in 9 s, finita alle 20:00:10 (`build.json`). Quasi tutti i layer erano in cache. Il package è stato risolto da `main` a `1b8faac`, il repository GUI era "Already up to date". Docker segnala "buildx isn't installed", senza conseguenze sulla build.
