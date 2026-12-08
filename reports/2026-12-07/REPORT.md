# CORNERSTONE — report della notte 2026-12-07

## 1. Esito in breve

- **Verdetto: nessun fallimento.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (campagna completa, non `--quick`).
- **Problema principale: il data store non viene aggiornato.** L'ultimo record SHARP NRT è del 2026-11-11 (25 giorni fa) e l'ultimo evento GOES del 2026-11-10 (26 giorni fa). Il ritardo cresce di 1 giorno a notte dal 25/11. L'aggiornamento incrementale funziona (`P3.update` ✅ su una copia), ma il data store vero non viene mai aggiornato.
- Il warn di `P11.inceptiontime_full` (TSS di test da −0.067 a −0.079 rispetto al riferimento) è **identico ogni notte dal 2026-11-25**. È uno scostamento sistematico, non una regressione.
- **Tempi:** la campagna è finita alle 22:51:52 (durata ≈ 2 h 52 min), con ≈ 7.6 h di margine sulla scadenza delle 06:30. L'exit code della campagna è 0.
- **Codice invariato:** gli stessi commit sono in uso dal 2026-11-27 (package `1b8faac`, GUI `871c1a2`).

## 2. Tabella dei risultati

| | test | durata (min) | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA no, 26.2 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 61 gg fa); NRT 4,746,570 righe (**ultimo record 25 gg fa**) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi, 3,609 coppie HARP-NOAA, **ultimo evento 26 gg fa** |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.51 | M+: DEF 1,541 YES / 48,393; NRT 1,323 YES / 43,275; 4–6 s per etichettatura |
| ✅ | P4.determinism | 0.18 | etichette identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | manca `/data/cornerstone.sqlite` |
| ✅ | P5.def_xgb | 2.81 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.6721; 17,457 campioni |
| ✅ | P5.def_all22 | 4.31 | 22 feature, test TSS 24h **0.7962** |
| ✅ | P7.reproduce | 2.02 | dataset e metriche identici (differenza max 0.0) |
| ✅ | P8.bundle | 0.08 | 6 artefatti, 962.7 MB; reimport: 6 saltati; import demo rifiutato |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; un box di errore su `compare` |
| ✅ | P1.package_tests | 0.09 | 30/30 |
| ✅ | P1.gui_unit | 0.09 | 236/236 |
| ✅ | P1.gui_integration | 2.11 | 7/7 (125.5 s) |
| ✅ | P6.lstm | 18.24 | test TSS 24h 0.5002 (val 0.6062) |
| ✅ | P6.inceptiontime | 2.66 | test TSS 24h 0.5063 (val 0.6144) |
| ✅ | P6.transformer | 7.62 | test TSS 24h 0.5213 (val 0.6363) |
| ✅ | P6.minirocket | 2.81 | test TSS 24h **0.2821** (val 0.3751) |
| ✅ | P3.update | 15.57 | GOES +210, harp_noaa +15, DEF +30,958, NRT +29,221 righe |
| ✅ | P6.other_models | 9.67 | 11/11 modelli funzionanti; test TSS 3h da 0.0048 a 0.4758 |
| ⚠️ | P11.inceptiontime_full | 100.55 | CV test TSS 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498 (Δ da −0.067 a −0.079) |
| ✅ | P12.store_unchanged | 0.01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` stanotte. Nessun traceback è registrato in `results.json`.

Un traceback **non bloccante** compare in `logs/P10.gui_pages.log`. Streamlit lo cattura e ripara la tabella da solo, quindi il test passa:

```
pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
'Conversion failed for column trn-20261207-201032-2275 with type object')
```

Una tabella della GUI ha una colonna per ogni training, e in quella colonna stanno insieme valori numerici e liste di finestre in formato stringa. Il log non dice quale pagina sia; dall'orario (20:12:26) sembra una delle pagine centrali della lista. Per correggerlo basta convertire quei valori in `str` prima di `st.dataframe`. Per riprodurlo: `NIGHTLY_ONLY=P10.gui_pages scripts/nightly/run.sh --quick`.

## 4. Criticità e avvertimenti

- **P2.sharp / P2.goes (warn): data store fermo.**
  - Ultimi dati: NRT `t_last` 2026-11-11 22:11, ultimo evento GOES 2026-11-10 20:23.
  - Soglie in `scripts/nightly/campaign.py:296`: NRT > 7 giorni, DEF > 90 giorni. Per GOES `campaign.py:346`: > 14 giorni.
  - DEF arriva al 2026-10-06 (61 giorni), quindi è ancora sotto la soglia, ma la supererà verso il 2027-01-04 se nessuno aggiorna.
  - `P3.update` dimostra che l'aggiornamento funziona: +29,221 righe NRT, +210 eventi GOES. Il test però lavora su `/nightly/store_copy`, e `P12.store_unchanged` conferma che il data store vero non viene toccato.
  - **Azione consigliata:** lanciare l'aggiornamento sul data store reale.
- **P11.inceptiontime_full (warn).**
  - CV test TSS 0.531 / 0.516 / 0.524 / 0.498 contro il riferimento 0.610 / 0.588 / 0.590 / 0.569 (`campaign.py:52`). La soglia del warn è |Δ| > 0.05 (`campaign.py:857`).
  - Il Δ è uguale al millesimo in tutte le notti complete dal 25/11, quindi il training è deterministico e lo scarto è sistematico.
  - Due possibili cause: un riferimento non più allineato alla pipeline attuale, oppure configurazione o dati diversi da quelli dell'esperimento di riferimento. I file non permettono di stabilire quale delle due.
  - Il training è durato 1.67 h, contro le ≈ 6 h stimate nel piano.
- **P5.def_all22: TSS 0.7962 con 22 feature**, contro 0.5793 con le 17 feature "pulite" sulla stessa finestra di 24 h.
  - Un salto di +0.22 è sospetto. Vale la pena controllare se una delle 5 feature in più porta informazione a posteriori o se è un artefatto dei valori mancanti.
  - Il valore è stabile da notte a notte.
- **MiniRocket e ROCKET: TSS bassi e non deterministici.**
  - `P6.minirocket` ha test TSS 24h 0.2821, cioè circa metà degli altri modelli profondi (0.50–0.52).
  - Il TSS di MiniRocket oscilla tra notti con lo stesso codice: 0.2213–0.3256 dal 26/11 al 07/12.
  - In `P6.other_models`, ROCKET (0.0728) e Autoformer (0.0048) hanno TSS vicino a 0. Va detto che lì l'addestramento è di 1 epoca e 1 fold.
- **Divario fra validazione e test.** Nei modelli P6 il TSS di test è circa 0.1 sotto quello di validazione, e in XGBoost DEF circa 0.08 sotto (0.669 contro 0.586 di media CV).
- **Valori mancanti.**
  - Quota di NaN nei dataset: 20.6 % (DEF) e 30.7 % (NRT).
  - DEF ha 268,247 record con patch vuota e il 4.77 % di `LAT_MIN` nullo; NRT ne ha 0.
- **Disco in calo costante.** Spazio libero: 54 GB (25/11) → 42 → 31 (01/12) → 28.5 (06/12) → **26.2 GB** stanotte, cioè −2.3 GB nell'ultima notte e circa 1.4 GB per notte in media. A questo ritmo il disco si esaurisce in circa 2–3 settimane. Il solo bundle di `P8.bundle` occupa 962.7 MB per notte; il resto non si può attribuire con i file disponibili.
- **Rete e build.**
  - `P3.update`: l'FTP GOES diretto va in timeout (`GOES 2026: direct FTP failed (TimeoutError: timed out)`) e si passa a urllib. Succede in tutte le notti dal 27/11.
  - La build Docker avvisa che `buildx` non è installato (vedi `run.log`).
- **`compare`:** la pagina mostra il box "comparison NOT valid — the evaluated samples differ; different inference sources; different splits". Sembra il comportamento atteso, perché la pagina confronta training su split diversi, ma i file non lo confermano.

## 5. Confronto con le notti precedenti

Il confronto principale è con il 2026-12-06 (stessi commit). Lo storico va dal 2026-11-25 al 2026-12-06.

- **Cambi di stato:** nessuno rispetto al 06/12. Nello storico: ROCKET e MiniRocket fallivano il 25/11 per `numba` assente e funzionano dal 26/11. `P3.update` è uscito con codice 1 il 25/11 (quick) e il 26/11, e passa dal 27/11. `P2.goes` è in warn dal 26/11.
- **TSS con variazione > 0.03:** nessuno. XGBoost, LSTM, InceptionTime, Transformer e P11 danno valori identici al 06/12. MiniRocket passa da 0.2981 a 0.2821 (−0.016), ROCKET da 0.060 a 0.0728 (+0.013).
- **Durate cresciute di oltre il 50 %:** solo `P3.update`, da 10.1 a 15.57 min (+54 %). È comunque dentro la variabilità storica, che va da 10.1 a 21.4 min (02/12) e dipende da JSOC/NOAA.

## 6. Test saltati

- `P4.legacy` è stato saltato perché manca `/data/cornerstone.sqlite`, il database precedente, che è opzionale. Il test è saltato in tutte le notti.
- Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`): 49 file, 652 MB, sha256 tutti verificati.

| serie | righe | HARP | dal | al | ritardo |
|---|---|---|---|---|---|
| SHARP DEF | 5,628,153 | 8,301 | 2010-04-30 | 2026-10-06 | 61 gg |
| SHARP NRT | 4,746,570 | 10,749 | 2012-09-14 | 2026-11-11 | 25 gg |
| GOES | 33,536 eventi (M 2,760 · X 155) | – | 2010 | 2026-11-10 | 26 gg |

**Tempi della pipeline** (DEF M+ 24h, XGBoost): labels 0.1 min · dataset 0.3 · split 0.6 · training + inferenza 1.9. Per NRT: labels 0.2 · dataset 0.2 · split 0.6. Per ogni etichettatura in `P4.labeling` servono 4.4–5.5 s. L'aggiornamento incrementale (`P3.update`) ha richiesto 933 s, di cui DEF 205 s e NRT 658 s.

**Metriche dei modelli** (TSS sul test, split DEF salvo indicazione):

| modello | config | 3h | 6h | 12h | 24h |
|---|---|---|---|---|---|
| XGBoost (17 feat.) | 5 fold | 0.594 | 0.596 | 0.581 | 0.579 |
| XGBoost NRT | 5 fold | – | – | – | 0.672 |
| XGBoost (22 feat.) | 5 fold | – | – | – | 0.796 |
| LSTM | 5 ep, 2 fold | – | – | – | 0.500 |
| InceptionTime | 5 ep, 2 fold | – | – | – | 0.506 |
| Transformer | 5 ep, 2 fold | – | – | – | 0.521 |
| MiniRocket | 2 fold | – | – | – | 0.282 |
| InceptionTime full (CV) | 100 ep, 5 fold | 0.531 | 0.516 | 0.524 | 0.498 |
| riferimento InceptionTime | – | 0.610 | 0.588 | 0.590 | 0.569 |

![SHARP records per month](figures/sharp_records_per_month.png)
![GOES events per year](figures/goes_events_per_year.png)
![Labels YES rate](figures/labels_yes_rate.png)

## 8. Ambiente

- **Package:** `cornerstone_db_package` `1b8faac` (`main`, pulito).
- **GUI:** `cornerstone_gui` `871c1a2` (`main`, pulito).
- **Software:** Python 3.10.22; torch 2.9.1+cpu, xgboost-cpu 3.1.2, numpy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, sktime 0.39.0.
- **Hardware:** 12 CPU, 24.6 GB RAM, nessuna CUDA (training solo su CPU); 26.2 GB liberi su disco.
- **Build dell'immagine Docker:** ok in 16 s, conclusa alle 20:00:17 UTC. Tutti i layer erano in cache tranne la copia della GUI; `main` del package risolto a `1b8faac`. C'è l'avviso che buildx non è installato.
