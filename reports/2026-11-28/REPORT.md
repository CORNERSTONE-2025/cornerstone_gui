# CORNERSTONE — report della notte 2026-11-28

## 1. Esito in breve

- **Esito: positivo, nessun fallimento.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (`summary.md`).
- I 3 avvertimenti sono **gli stessi delle notti precedenti**: data store non aggiornato (ultimo record NRT di 16 giorni fa, ultimo evento GOES di 17 giorni fa) e InceptionTime completo sotto il riferimento di 0,067–0,079 TSS su tutte le finestre.
- Il punto più importante da guardare è il data store fermo all'11/11: `P3.update` mostra che un aggiornamento funziona (exit 0, +155 eventi GOES, +22.711 righe DEF, +17.212 NRT), ma è stato fatto solo su una copia.
- **Tempi:** la notte è finita in anticipo. Inizio alle 20:00:01, fine alle 22:53:16 (`run.log`, exit code 0), cioè circa 7 h 37 min prima della scadenza delle 06:30.

## 2. Tabella dei risultati

| | test | durata (min) | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0,02 | 12 CPU, 24,6 GB RAM, CUDA no, 36,8 GB liberi |
| ✅ | P2.manifest | 0,01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0,05 | DEF 5.628.153 righe (ultimo record 52 g fa), NRT 4.746.570 (16 g fa) |
| ⚠️ | P2.goes | 0,00 | 33.536 eventi, ultimo 2026-11-10 (17 g fa), 3.609 coppie HARP-NOAA |
| ✅ | P9.validation | 0,13 | 25/25 controlli |
| ✅ | P4.labeling | 0,51 | DEF M: 1.541 YES/48.393; NRT M: 1.323 YES/43.275; 4–6 s per etichettatura |
| ✅ | P4.determinism | 0,18 | identiche (43.275 righe) |
| ⏭️ | P4.legacy | 0,00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2,81 | TSS test 3h 0,5942 · 6h 0,5964 · 12h 0,5811 · 24h 0,5793; 21.325 campioni |
| ✅ | P5.nrt_xgb | 1,95 | TSS test 24h 0,6721; 17.457 campioni |
| ✅ | P5.def_all22 | 4,31 | 22 feature, TSS test 24h **0,7962** |
| ✅ | P7.reproduce | 2,02 | dataset e metriche identici (Δ max 0,0) |
| ✅ | P8.bundle | 0,07 | 6 artefatti, 962,7 MB, reimport saltato 6/6, import demo rifiutato |
| ✅ | P10.gui_pages | 0,09 | 11 pagine, 0 eccezioni; riquadro d'errore in `compare` |
| ✅ | P1.package_tests | 0,08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0,09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2,11 | 7 test, 0 falliti (125,5 s) |
| ✅ | P6.lstm | 18,19 | TSS test 24h 0,5002 (val 0,6062) |
| ✅ | P6.inceptiontime | 2,71 | TSS test 24h 0,5063 (val 0,6144) |
| ✅ | P6.transformer | 7,87 | TSS test 24h 0,5213 (val 0,6363) |
| ✅ | P6.minirocket | 2,81 | TSS test 24h **0,2809** (val 0,3827) |
| ✅ | P3.update | 12,1 | GOES +155, harp_noaa +13, DEF +22.711, NRT +17.212 |
| ✅ | P6.other_models | 14,89 | 11/11 modelli funzionanti, 0 falliti |
| ⚠️ | P11.inceptiontime_full | 100,1 | TSS test CV 3h 0,531 · 6h 0,516 · 12h 0,524 · 24h 0,498 (Δ −0,067…−0,079) |
| ✅ | P12.store_unchanged | 0,01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail`. Il log della notte (`run.log`) non contiene traceback di test. L'unico traceback nei log è un avviso non bloccante di Streamlit, descritto nella sezione 4.

## 4. Criticità e avvertimenti

**Avvertimenti (`warn`)**

- **P2.sharp:** l'ultimo record NRT è del 2026-11-11 22:11, cioè 16 giorni fa (soglia 7 giorni, `campaign.py:296`). DEF arriva al 2026-10-06, 52 giorni fa: è sotto la sua soglia di 90 giorni, quindi non viene segnalato. Il ritardo cresce di un giorno a ogni notte (13 → 14 → 15 → 16 giorni dal 25/11): **il data store reale non viene aggiornato.**
- **P2.goes:** l'ultimo evento GOES è del 2026-11-10, 17 giorni fa (soglia 14 giorni, `campaign.py:346`). È passato da pass a warn il 26/11, quando il ritardo ha superato la soglia.
  - Per entrambi i warn: `P3.update` dimostra che l'aggiornamento incrementale funziona. Lanciarlo sullo store reale dovrebbe risolverli.
- **P11.inceptiontime_full:** la TSS di test media sui 5 fold è sotto il riferimento (`campaign.py:52`: 0,610 / 0,588 / 0,590 / 0,569, esperimento GUI del 2026-11-12):

  | finestra | 3h | 6h | 12h | 24h |
  |---|---|---|---|---|
  | Δ | −0,079 | −0,072 | −0,067 | −0,071 |

  - Anche la TSS in inferenza è più bassa: 0,519 / 0,520 / 0,531 / 0,493.
  - I valori sono **identici al millesimo dal 25/11**, quindi lo scarto è sistematico e non dovuto al caso.
  - Lo split usato è `random` (`split_config.example.json:37` nella copia locale del pacchetto), come il riferimento.
  - Altra stranezza: l'addestramento dura 1,66 h contro le ~6 h stimate in `NIGHTLY_TESTS.md:40`. Forse c'è un early stopping (patience 20, `cs_gui/pipeline.py:71-78`), ma dai file non si può verificare.
  - Dai file non si riesce a capire la causa. Conviene confrontare la configurazione di training con quella dell'esperimento del 12/11.

**Valori sospetti nei test passati**

- **P5.def_all22:** la TSS 24h è 0,7962, cioè 0,217 sopra le 17 feature "clean" (0,5793). È un salto molto grande, che potrebbe indicare una feature che "trapela" il target o la posizione temporale. Il test controlla solo che le feature siano 22 (`campaign.py:630`) e non fa controlli su TSS o leakage. Il valore è stabile in tutte le notti.
- **P6.minirocket:** TSS test 0,2809 (val 0,3827), molto più bassa di LSTM, InceptionTime e Transformer (0,50–0,52).
- **P6.other_models:** in `campaign.py:799` tutti girano con 1 epoca e 1 fold. Con TSS 3h quasi nulla ci sono **Autoformer 0,0048**, **ROCKET 0,0843** e LightTS 0,1836. Il test verifica solo che girino.
- **P10.gui_pages:**
  - La pagina `compare` mostra "comparison NOT valid — … different splits". È un messaggio previsto (`campaign.py:715`).
  - Nel log `logs/P10.gui_pages.log` c'è anche un `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261128-201023-5411`, che Streamlit corregge da solo.
  - Dall'ordine dei log sembra venire dalla 5ª pagina (`experiments`). Probabilmente si tratta della tabella di diff delle configurazioni, con tipi misti in una colonna (`app/views/experiments.py:151`). È cosmetico.
- **Qualità dei dati:**
  - DEF ha `LAT_MIN` nullo nel 4,77% delle righe e 268.247 record con patch vuota (NRT: 0).
  - GOES: 22 eventi senza picco, 1 evento con satellite `////`, 5 con `SDO`.
  - L'etichettatura associa 33.525 eventi su 33.536 presenti: la differenza di 11 non è spiegata nei file.
  - NRT ha molti più eventi non associati di DEF (4.708 contro 1.114).
- **P3.update:** il download FTP diretto di GOES è andato in timeout (`TimeoutError`). Il fallback via urllib ha funzionato.
- **Disco:** lo spazio libero continua a scendere: 53,9 GB (25/11) → 41,8 → 41,2 → **36,8 GB** (−4,4 GB in una notte). È ancora sopra la soglia di 20 GB, ma andrebbero ripulite le cartelle `workspace/` delle notti vecchie.

## 5. Confronto con le notti precedenti

Il confronto principale è con il 2026-11-27, che ha gli stessi commit (pacchetto `1b8faac`, GUI `871c1a2`).

- **Cambi di stato rispetto al 27/11:** nessuno.
- **Cambi di stato nelle notti prima:**
  - `P6.minirocket`: fail il 25/11 (`numba` mancante) → pass dal 26/11.
  - `P6.other_models`: warn il 25/11 (ROCKET fallito) → pass dal 26/11.
  - `P3.update`: fail il 25 e il 26/11 (exit 1) → pass dal 27/11.
  - `P2.goes`: pass il 25/11 → warn dal 26/11.
- **Metriche cambiate di più di 0,03 TSS:** solo ROCKET (P6.other_models), da 0,0368 a 0,0843 (+0,048). Ma con 1 epoca e un valore vicino a zero non è un segnale significativo. Tutte le altre TSS sono identiche al 27/11, tranne MINIROCKET (+0,009).
- **Durate cresciute più del 50%:** nessun test. Dentro `P6.other_models`, però:
  - TimesNet passa da 0,7 a 5,7 min;
  - Autoformer passa da 5,6 a 0,7 min.

  Sembra uno scambio: il tempo totale del test è rimasto stabile (14,5 → 14,9 min).
- **Durate diminuite:** P5.nrt_xgb 6,96 → 1,95 min, P5.def_all22 9,32 → 4,31, P3.update 17,2 → 12,1.
- **Numero di test nelle suite:** i test del pacchetto sono passati da 27 a 30 con il commit `1b8faac` (dal 27/11). I test unitari GUI sono passati da 44 a 236 con `871c1a2` (dal 26/11).

## 6. Test saltati

- **P4.legacy:** `/data/cornerstone.sqlite` non c'è su questa macchina (anche `legacy_sqlite: false` in P0.env). Il vecchio database è opzionale e il test è saltato in tutte le notti. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`): 49 file, 652 MB, manifest verificato e invariato dopo i test.

| dataset | righe | HARP | periodo | ritardo |
|---|---|---|---|---|
| sharp/DEF | 5.628.153 | 8.301 (max 15222) | 2010-04-30 → 2026-10-06 | 52 g |
| sharp/NRT | 4.746.570 | 10.749 (max 14198) | 2012-09-14 → 2026-11-11 | 16 g |
| goes/swpc_events | 33.536 | — | 2010 → 2026-11-10 | 17 g |
| harp_noaa | 3.609 coppie | — | — | — |

**Tempi della pipeline** (min):

| catena | labels | dataset | split | train+inferenza |
|---|---|---|---|---|
| DEF clean (P5.def_xgb) | 0,1 | 0,3 | 0,6 | 1,9 |
| NRT clean (P5.nrt_xgb) | 0,2 | 0,2 | 0,6 | n.d. |
| DEF all22 (P5.def_all22) | 0,1 | 0,6 | 1,0 | n.d. |

- L'aggiornamento completo da JSOC/NOAA ha richiesto 725 s: DEF 230 s, NRT 437 s.
- Il bundle è stato esportato e importato in 4,1 s.

**Metriche dei modelli** (split DEF M+, CPU):

| modello | config | TSS val (CV) | TSS test (inferenza) |
|---|---|---|---|
| XGBoost DEF 17 feat. | 5 fold, 4 finestre | 0,668–0,669 | 0,579–0,596 |
| XGBoost NRT | 5 fold, 24h | n.d. | 0,6721 |
| XGBoost DEF 22 feat. | 5 fold, 24h | n.d. | 0,7962 |
| LSTM | 5 ep., 2 fold, 24h | 0,6062 | 0,5002 |
| InceptionTime | 5 ep., 2 fold, 24h | 0,6144 | 0,5063 |
| Transformer | 5 ep., 2 fold, 24h | 0,6363 | 0,5213 |
| MiniRocket | 5 ep., 2 fold, 24h | 0,3827 | 0,2809 |
| InceptionTime completo | 100 ep., 5 fold | test CV 0,498–0,531 | 0,493–0,531 |

I modelli rimanenti (1 epoca, 3h) hanno queste TSS di test:

| modello | TSS 3h |
|---|---|
| Informer | 0,476 |
| Reformer | 0,469 |
| Pyraformer | 0,462 |
| TimesNet | 0,457 |
| Nonstationary_Transformer | 0,443 |
| DLinear | 0,368 |
| FEDformer | 0,339 |
| ONEFITSALL | 0,240 |
| LightTS | 0,184 |
| ROCKET | 0,084 |
| Autoformer | 0,005 |

![Record SHARP per mese](figures/sharp_records_per_month.png)
![Eventi GOES per anno](figures/goes_events_per_year.png)
![Tasso di YES delle etichette](figures/labels_yes_rate.png)

## 8. Ambiente

- **Pacchetto `cornerstone_db_package`:** `1b8faac4eb0e868698d394064752a31e2ad36af0` (main, pulito).
- **GUI:** `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (main, pulito).
- **Software:** Python 3.10.22, torch 2.9.1+cpu, xgboost-cpu 3.1.2, sktime 0.39.0, numpy 2.2.6, pandas 2.3.3.
- **Hardware:** 12 CPU, 24,6 GB di RAM, CUDA non disponibile (tutto su CPU). Sul disco dei risultati restano 36,8 GB liberi.
- **Immagine Docker:** build riuscita in 7 s (`build.json`: `ok: true`), con il pacchetto preso da GitHub `main` @ `1b8faac`. Quasi tutti i layer sono in cache.
  - Avviso nel log: "Docker Compose is configured to build using Bake, but buildx isn't installed". Non ha conseguenze.
