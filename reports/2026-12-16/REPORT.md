# CORNERSTONE — rapporto della campagna notturna del 2026-12-16

## 1. Esito in breve

- **Esito: nessun fallimento.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (campagna completa, non `--quick`).
- Il problema principale **non riguarda il codice ma i dati**: il data store di produzione non viene aggiornato da settimane (ultimo record SHARP NRT 34 giorni fa, ultimo evento GOES 35 giorni fa). L'aggiornamento di prova (P3.update) funziona: si tratta solo di lanciarlo sullo store vero.
- Il warn di P11 (InceptionTime completo, TSS circa 0.07 sotto il riferimento) è identico, cifra per cifra, a quello delle notti precedenti: non è una regressione.
- Ci sono due rallentamenti nuovi rispetto al 2026-12-15, con commit identici: lo split NRT passa da 0.6 a 5.6 min e il training breve di InceptionTime da 2.7 a 7.7 min.
- **Tempi:** la campagna è partita alle 20:00:11 ed è finita alle 22:54:11 (circa 2 h 54 min), molto prima della scadenza delle 06:30. Exit code 0.

## 2. Tabella dei risultati

| | test | durata (min) | valori chiave |
|---|---|---|---|
| ✅ | P0.env | 0.04 | 12 CPU, 24.6 GB RAM, CUDA False, 22.3 GB liberi |
| ✅ | P2.manifest | 0.02 | 49 file, 652 MB, tutti gli sha256 verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 70 gg fa); NRT 4,746,570 righe (ultimo record **34 gg fa**) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi, ultimo il 2026-11-10 (**35 gg fa**); 3,609 coppie HARP-NOAA |
| ✅ | P9.validation | 0.16 | 25/25 controlli |
| ✅ | P4.labeling | 0.48 | M+: DEF 1,541 YES/48,393, NRT 1,323 YES/43,275; 4–5 s per etichettatura; 0 violazioni |
| ✅ | P4.determinism | 0.17 | etichette identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2.76 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 6.91 | test TSS 24h 0.6721; 17,457 campioni (split 5.6 min, vedi §4) |
| ✅ | P5.def_all22 | 4.21 | 22 feature, test TSS 24h 0.7962 |
| ✅ | P7.reproduce | 1.92 | dataset e metriche identici (differenza max 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, reimport: 6 saltati |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; riquadro d'errore (atteso) in `compare` |
| ✅ | P1.package_tests | 0.08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.05 | 7 test, 0 falliti (121.8 s) |
| ✅ | P6.lstm | 18.04 | test TSS 24h 0.5002 (5 epoche, 2 fold) |
| ✅ | P6.inceptiontime | 7.67 | test TSS 24h 0.5063 |
| ✅ | P6.transformer | 7.47 | test TSS 24h 0.5213 |
| ✅ | P6.minirocket | 2.81 | test TSS 24h 0.2563 |
| ✅ | P3.update | 9.52 | +268 GOES, +30 HARP-NOAA, +46,519 DEF, +42,923 NRT |
| ✅ | P6.other_models | 9.62 | 11/11 modelli funzionanti (TSS 3h tra 0.0048 e 0.4758) |
| ⚠️ | P11.inceptiontime_full | 99.75 | CV test TSS 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498 (Δ da −0.067 a −0.079 rispetto al riferimento) |
| ✅ | P12.store_unchanged | 0.00 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` stanotte. Nei `results.json` gli ultimi `fail` risalgono al 2026-11-25 e al 2026-11-26.

## 4. Criticità e avvertimenti

**Warn**

- **P2.sharp / P2.goes: lo store è vecchio.**
  - NRT: `t_last` = 2026-11-11 22:11. La soglia è 7 giorni (`scripts/nightly/campaign.py:296`).
  - GOES: ultimo evento il 2026-11-10 20:23. La soglia è 14 giorni (`campaign.py:346`).
  - DEF: `t_last` = 2026-10-06, 70 giorni fa. È sotto la soglia di 90 giorni, quindi non genera warn.
  - Il ritardo cresce di 1 giorno a notte: il 2026-12-10 era di 28 giorni. Lo store di produzione quindi non viene mai aggiornato.
  - P3.update dimostra che l'aggiornamento funziona sulla copia (exit code 0, 9.5 min).
  - **Azione consigliata:** lanciare `update_all` sullo store reale.
- **P11.inceptiontime_full:** il delta rispetto a `REFERENCE_INCEPTIONTIME_TEST_TSS` (`campaign.py:52`) supera 0.05 su tutte le finestre. I valori sono identici al 2026-12-15 e a tutte le notti dal 2026-12-10 in poi, quindi è uno scarto sistematico e non una regressione. Va deciso se il riferimento è ancora appropriato o se c'è una differenza di configurazione rispetto all'esperimento originale. Dai file non si può stabilire quale delle due.

**Anomalie con test passati**

- **Rallentamenti nuovi.** I commit sono gli stessi della notte prima, quindi la causa è probabilmente l'ambiente (carico della macchina?). Non è determinabile dai file.
  - P5.nrt_xgb: `split_min` 5.6 contro 0.6 in tutte le notti precedenti.
  - P6.inceptiontime: `training_min` 7.4 contro circa 2.5.
- **P5.def_all22:** TSS 24h 0.7962, molto più alto delle 17 feature "clean" (0.5793 sullo stesso schema). Il valore è stabile da più notti. Vale la pena verificare che nessuna delle 5 keyword aggiuntive introduca un leakage, cioè informazione disponibile solo dopo l'emissione della previsione.
- **TSS molto bassi in P6.other_models** (1 epoca, quindi poco indicativi):
  - Autoformer 0.0048
  - ROCKET 0.0778
  - LightTS 0.1836
- **P6.minirocket non è deterministico:** il TSS oscilla tra 0.21 e 0.30 da una notte all'altra (0.2106–0.3029 tra 12-10 e 12-16), mentre gli altri modelli P6 restano identici. È probabilmente un seed non fissato.
- **P10.gui_pages:**
  - Il riquadro d'errore in `compare` è il controllo di validità voluto (`app/views/compare.py:75`), non un bug.
  - Il log contiene però un traceback `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261216-201516-83af`. Streamlit lo corregge da solo.
  - Dai timestamp viene dalla pagina `experiments`. Causa probabile: la tabella di diff a colonne miste in `app/views/experiments.py:151`.
  - Il traceback è presente in tutte le 22 notti registrate. È solo estetico: basterebbe convertire i valori del diff in stringa.
- **P3.update:**
  - L'FTP diretto verso NOAA va in timeout e scatta il fallback urllib (`GOES 2026: direct FTP failed (TimeoutError: timed out)`). Succede anche nelle notti precedenti.
  - `harp_noaa` +30, mentre in tutte le notti precedenti era +15: dato da tenere d'occhio, non necessariamente un problema.
- **Qualità dei dati SHARP DEF:**
  - `LAT_MIN` nullo nel 4.77% dei record.
  - 268,247 record con patch vuota. In NRT sono 0.
- **Qualità dei dati GOES:**
  - 22 eventi senza picco.
  - Satellite anomalo `////` (1 evento) e 5 eventi `SDO`.
- **Dataset:** il `nan_ratio_overall` è 0.206 per DEF e 0.307 per NRT.
- **Disco:** 22.3 GB liberi (23 GB il 2026-12-15). Ogni bundle P8 occupa 962.7 MB.
- **Build:** warning `Docker Compose is configured to build using Bake, but buildx isn't installed`. È innocuo.
- **Autenticazione del job:** `report.log` segnala che il login di Claude scade tra il 2026-12-20 e il 2026-12-23. Va rinnovato (`claude auth login` o `claude setup-token`), altrimenti i prossimi report non verranno generati.

## 5. Confronto con le notti precedenti

Confronto principale con il **2026-12-15**, che usa gli stessi commit (`1b8faac` / `871c1a2`); dove utile, anche con le notti dal 2026-12-10.

- **Cambi di stato:** nessuno. I 3 warn e lo skip sono gli stessi da almeno il 2026-12-10.
- **Metriche spostate di più di 0.03 TSS:** solo P6.minirocket, 24h da 0.2217 a 0.2563 (+0.035). Rientra nell'oscillazione abituale di questo modello (vedi §4). Tutti gli altri TSS sono identici. ROCKET 3h passa da 0.0598 a 0.0778 (+0.018, sotto soglia).
- **Durate cresciute di più del 50%:**

| test | 12-15 (min) | 12-16 (min) | variazione |
|---|---|---|---|
| P5.nrt_xgb | 1.95 | 6.91 | +254% (split 0.6 → 5.6) |
| P6.inceptiontime | 2.66 | 7.67 | +188% (training 2.5 → 7.4) |
| P9.validation | 0.12 | 0.16 | +33% (trascurabile) |
| P2.manifest | 0.01 | 0.02 | trascurabile (sotto il minuto) |

  P3.update: 9.52 min contro 9.05, stabile (nelle notti 12-11 e 12-12 era arrivato a 13.9 e 27.0 min).

## 6. Test saltati

- **P4.legacy:** `/data/cornerstone.sqlite` non è presente su questa macchina; il database precedente è opzionale. Il confronto con le tabelle statiche non è mai stato eseguito nelle notti visibili.
- Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato e invariato a fine campagna)

| serie | righe | HARP | intervallo | ritardo |
|---|---|---|---|---|
| SHARP DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 → 2026-10-06 | 70 gg |
| SHARP NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 → 2026-11-11 | 34 gg |
| GOES eventi | 33,536 | — | 2010 → 2026-11-10 | 35 gg |
| HARP-NOAA | 3,609 coppie | — | — | — |

Classi GOES: C 20,647 · B 9,873 · M 2,760 · X 155 · A 101.

**Tempi della pipeline (P5.def_xgb, DEF M+):**

| passo | min |
|---|---|
| etichette | 0.1 |
| dataset | 0.2 |
| split | 0.6 |
| training + inferenza | 1.9 |

Per NRT: etichette 0.2, dataset 0.2, split 5.6 min. Etichettatura completa: 4–5 s per serie e classe. Aggiornamento da JSOC/NOAA: 570 s.

**Metriche dei modelli (test TSS, inferenza)**

| modello | config | 3h | 6h | 12h | 24h |
|---|---|---|---|---|---|
| XGBoost DEF (17 feature) | 5 fold | 0.5942 | 0.5964 | 0.5811 | 0.5793 |
| XGBoost NRT | 5 fold | — | — | — | 0.6721 |
| XGBoost DEF (22 feature) | 5 fold | — | — | — | 0.7962 |
| LSTM | 5 ep, 2 fold | — | — | — | 0.5002 |
| InceptionTime | 5 ep, 2 fold | — | — | — | 0.5063 |
| Transformer | 5 ep, 2 fold | — | — | — | 0.5213 |
| MiniRocket | 5 ep, 2 fold | — | — | — | 0.2563 |
| InceptionTime completo | 100 ep, 5 fold | 0.5194 | 0.5201 | 0.5314 | 0.4933 |
| riferimento InceptionTime (CV) | — | 0.610 | 0.588 | 0.590 | 0.569 |

Per XGBoost DEF la media CV su validation è circa 0.67 e su test circa 0.58. Non c'è leakage tra test e train/val: 0 HARP e 0 campioni condivisi.

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Quota di etichette YES per anno](figures/labels_yes_rate.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Package** `cornerstone_db_package`: commit `1b8faac4eb0e868698d394064752a31e2ad36af0` (main, pulito).
- **GUI** `cornerstone_gui`: commit `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (main, pulito). Sono gli stessi commit della notte precedente.
- **Hardware:** 12 CPU, 24.6 GB RAM, CUDA non disponibile (torch `2.9.1+cpu`), 22.3 GB liberi su disco.
- **Software:**
  - Python 3.10.22
  - numpy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0, h5py 3.15.1
- **Immagine Docker:** build riuscita in 7 s (`build.json`: `ok: true`). Quasi tutti i layer erano in cache. Package preso da `main` su GitHub (`1b8faac`), immagine `cornerstone-gui:latest`.
