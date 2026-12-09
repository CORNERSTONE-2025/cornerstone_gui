# CORNERSTONE — rapporto della notte 2026-12-08

## 1. Esito in breve

- **Esito: verde con avvertimenti.** Su 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip. Nessun fallimento e nessuna regressione di stato rispetto al 2026-12-07.
- I 3 warn sono quelli di ogni notte dal 2026-11-26: data store di produzione fermo (ultimo record NRT 26 giorni fa, ultimo evento GOES 27 giorni fa) e InceptionTime completo sotto il riferimento di 0.067–0.079 TSS.
- **Il problema principale è che il data store non viene aggiornato.** L'aggiornamento incrementale funziona (P3.update aggiunge circa 31 k righe per serie sulla copia), ma nessuno lo esegue sullo store reale.
- Unica novità della notte: MINIROCKET ha test TSS 0.388, contro 0.2213–0.3256 nelle notti precedenti, a parità di codice.
- La campagna è finita **in tempo**: 20:00:10 → 22:56:49 (circa 177 min), con scadenza alle 06:30 e `campaign exit code 0`.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---:|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA False, 27.1 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 62 gg fa); NRT 4,746,570 righe (**26 gg fa**) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi, ultimo 2026-11-10 (**27 gg fa**); 3,609 coppie HARP-NOAA |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.50 | DEF_M 1,541 YES/48,393; NRT_M 1,323 YES/43,275; 4–5 s per etichettatura; 0 violazioni |
| ✅ | P4.determinism | 0.18 | identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2.76 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.90 | test TSS 24h 0.6721; 17,457 campioni |
| ✅ | P5.def_all22 | 4.31 | 22 feature, test TSS 24h **0.7962** |
| ✅ | P7.reproduce | 2.02 | dataset identico, differenza massima delle metriche 0.0 |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, 6/6 saltati alla reimportazione |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; riquadro d'errore in `compare` |
| ✅ | P1.package_tests | 0.08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.09 | 7 test, 0 falliti (123.9 s) |
| ✅ | P6.lstm | 18.19 | test TSS 24h 0.5002 (5 epoche, 2 fold) |
| ✅ | P6.inceptiontime | 2.71 | test TSS 24h 0.5063 |
| ✅ | P6.transformer | 7.72 | test TSS 24h 0.5213 |
| ✅ | P6.minirocket | 2.91 | test TSS 24h **0.388** (val 0.3724) |
| ✅ | P3.update | 20.90 | goes +217, harp_noaa +15, DEF +31,792, NRT +31,287 |
| ✅ | P6.other_models | 9.62 | 11/11 modelli girano; TSS 3h tra 0.0048 e 0.4758 |
| ⚠️ | P11.inceptiontime_full | 100.30 | CV test TSS 3h 0.531 · 6h 0.5164 · 12h 0.5235 · 24h 0.4979 (Δ da −0.067 a −0.079) |
| ✅ | P12.store_unchanged | 0.01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` questa notte.

## 4. Criticità e avvertimenti

**Warn**

- **P2.sharp e P2.goes: data store fermo.** L'ultimo record NRT è del 2026-11-11 22:11 e l'ultimo evento GOES del 2026-11-10 20:23. Le soglie sono 7 giorni per NRT e 14 per GOES (`scripts/nightly/campaign.py:296`, `:346`). Il DEF arriva al 2026-10-06, cioè 62 giorni fa: sotto la soglia di 90 giorni, quindi non segnalato. Il ritardo cresce di un giorno ogni notte dal 2026-11-25. P3.update dimostra che l'aggiornamento da JSOC/NOAA funziona, però lavora solo su una copia che poi viene cancellata (`campaign.py:819-833`). **Azione:** lanciare `update_all` sullo store reale `/data/datastore`.
- **P11.inceptiontime_full: TSS sotto il riferimento.** Il riferimento è `REFERENCE_INCEPTIONTIME_TEST_TSS`, cioè l'esperimento GUI del 2026-11-12 sullo store del 2026-11-12 (`campaign.py:50-52`). Il Δ è identico al millesimo in tutte le notti dal 2026-11-25. È quindi un divario sistematico e non una regressione. È probabile che il setup della notte (split, store, configurazione) non coincida con quello del riferimento, ma dai file non si può stabilire quale differenza lo causi. Se si ritiene corretto il risultato notturno, il riferimento va riallineato. Altrimenti bisogna confrontare la configurazione di training dell'esperimento del 2026-11-12 con `DEFAULT_TRAINING_CONFIG`.

**Sospetti in test passati**

- **P6.minirocket: TSS 0.388**, contro 0.2213–0.3256 nelle notti dal 2026-11-26 al 2026-12-07 (0.2821 la notte prima). Il codice è identico dal 2026-11-27 e LSTM, InceptionTime e Transformer danno valori identici ogni notte. MINIROCKET quindi **non è deterministico**: c'è un seed non fissato, probabilmente nelle kernel random di sktime. La sua TSS è anche molto inferiore agli altri modelli neurali (circa 0.50).
- **P5.def_all22: TSS 0.7962**, contro 0.5793 con le 17 feature "clean" sullo stesso split (+0.22). Lo scarto è stabile, ma così grande da far sospettare che alcune delle 22 keyword portino informazione non disponibile al momento della previsione (leakage). Da verificare quali keyword escluse da `CLEAN_FEATURES` (`campaign.py:54-56`) pesano nel modello.
- **P6.other_models:** con 1 epoca, Autoformer (TSS 0.0048) e ROCKET (0.049) sono di fatto casuali. Questo test controlla solo che il modello giri, però conviene tenerlo presente.
- **P10.gui_pages:** non ci sono eccezioni, ma nel log c'è un `pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64', 'Conversion failed for column trn-20261208-201018-f6a2 with type object')`. Streamlit lo corregge da solo. Una pagina mette in una stessa colonna di un dataframe valori di tipo misto (liste come stringa e interi). Dal log non si capisce quale pagina sia (timestamp 20:12:11.221). La pagina `compare` mostra "comparison NOT valid" perché confronta inferenze su split diversi: il test lo considera atteso (`campaign.py:715-717`).
- **P3.update:** "GOES 2026: direct FTP failed (TimeoutError: timed out)". Il fallback via urllib ha funzionato. Il timeout FTP compare anche nelle notti dal 2026-11-27.
- **Dati:** DEF ha 268,247 record di patch vuote e il 4.77% di `LAT_MIN` nulli. Il dataset DEF ha `nan_ratio_overall` 0.206, il NRT 0.307. GOES ha 22 eventi senza picco e 1 satellite "////".
- **P6.lstm (18.2 min)** è di gran lunga il più lento fra i training brevi, ma è stabile rispetto alle notti precedenti. Il disco ha 27.1 GB liberi: per ora è sufficiente (il bundle occupa 962.7 MB).

## 5. Confronto con le notti precedenti

Notti disponibili: dal 2026-11-25 al 2026-12-07, più due run `_quick`. Il confronto principale è con il 2026-12-07, che ha gli stessi commit.

- **Cambi di stato:** nessuno rispetto al 2026-12-07 (21/3/0/1 anche allora). Nello storico: il 2026-11-25 fallivano P6.minirocket (`numba` mancante) e P3.update (exit code 1), e P6.other_models era in warn (ROCKET). Il 2026-11-26 P3.update falliva ancora. Tutti risolti dal 2026-11-27.
- **Metriche che si sono mosse di più di 0.03 TSS:** solo P6.minirocket 24h, da 0.2821 a 0.388 (+0.106, vedi §4). ROCKET passa da 0.0728 a 0.049 (−0.024, sotto la soglia). Tutte le altre metriche XGBoost, neurali e P11 sono identiche.
- **Durate cresciute di più del 50%:** nessuna. La più vicina è P3.update, da 15.57 a 20.9 min (+34%). La sua durata oscilla fra 10.1 e 21.4 min nelle ultime notti e dipende dalla rete JSOC/NOAA. Il volume da recuperare cresce ogni notte perché lo store non viene aggiornato.

## 6. Test saltati

- **P4.legacy:** `/data/cornerstone.sqlite` non è presente su questa macchina (il vecchio database è opzionale). È saltato in tutte le notti. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato e invariato a fine notte)

| dataset | righe | HARP | periodo | ritardo |
|---|---:|---:|---|---:|
| sharp/DEF | 5,628,153 | 8,301 | 2010-04-30 → 2026-10-06 | 62 gg |
| sharp/NRT | 4,746,570 | 10,749 | 2012-09-14 → 2026-11-11 | 26 gg |
| goes/swpc_events | 33,536 | — | 2010 → 2026-11-10 | 27 gg |
| harp_noaa | 3,609 coppie | — | — | — |

**Tempi della pipeline** (minuti, da `times_min`)

| catena | etichette | dataset | split | train+inferenza |
|---|---:|---:|---:|---:|
| P5.def_xgb | 0.1 | 0.2 | 0.6 | 1.9 |
| P5.nrt_xgb | 0.2 | 0.2 | 0.6 | n/d |
| P5.def_all22 | 0.1 | 0.6 | 1.0 | n/d |

L'aggiornamento P3 ha richiesto 1253 s: DEF 131 s su 3 richieste, NRT 418 s su 13 richieste. Il bundle P8 ha richiesto 4 s.

**Metriche dei modelli** (test TSS in inferenza; split DEF M+ salvo NRT)

| modello | 3h | 6h | 12h | 24h | note |
|---|---:|---:|---:|---:|---|
| XGBoost DEF (17 feature) | 0.5942 | 0.5964 | 0.5811 | 0.5793 | CV val circa 0.667 |
| XGBoost NRT | — | — | — | 0.6721 | |
| XGBoost DEF (22 feature) | — | — | — | 0.7962 | possibile leakage |
| LSTM (5 ep.) | — | — | — | 0.5002 | |
| InceptionTime (5 ep.) | — | — | — | 0.5063 | |
| Transformer (5 ep.) | — | — | — | 0.5213 | |
| MINIROCKET | — | — | — | 0.388 | non deterministico |
| InceptionTime completo (100 ep., 5 fold) | 0.5194 | 0.5201 | 0.5314 | 0.4933 | riferimento 0.610 / 0.588 / 0.590 / 0.569 |

![Record SHARP per mese](figures/sharp_records_per_month.png)
![Eventi GOES per anno](figures/goes_events_per_year.png)
![Tasso di YES delle etichette](figures/labels_yes_rate.png)

## 8. Ambiente

- **Package** `cornerstone_db_package` 1b8faac (HEAD, pulito). **GUI** `cornerstone_gui` 871c1a2 (main, pulito). Entrambi invariati dal 2026-11-27.
- **Macchina:** 12 CPU, 24.6 GB RAM, CUDA non disponibile (torch 2.9.1+cpu, tutti i training su CPU), 27.1 GB liberi su disco. Python 3.10.22, numpy 2.2.6, pandas 2.3.3, xgboost-cpu 3.1.2, sktime 0.39.0.
- **Immagine Docker:** build riuscita (`ok: true`, 8 s, quasi tutti i layer in cache) alle 2026-12-08T20:00:09Z, `cornerstone-gui:latest`. Il package è stato preso da GitHub `main` @ 1b8faac. C'è un avviso innocuo: "buildx isn't installed".
