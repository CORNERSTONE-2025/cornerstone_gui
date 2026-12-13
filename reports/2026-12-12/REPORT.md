# CORNERSTONE — report della notte 2026-12-12

## 1. Esito in breve

- **Verdetto: notte verde, nessun fallimento.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip.
- La campagna è partita alle 20:00:08 e si è chiusa alle 23:07:30 (exit code 0), ben prima della scadenza delle 06:30 (margine di circa 7 h 20 min).
- **Il problema principale è il data store di produzione (`/data/datastore`), che non viene aggiornato.** L'ultimo record NRT risale a 30 giorni fa, l'ultimo evento GOES a 31 giorni fa. Il numero di righe è identico in tutte le notti dal 2026-11-25. Eppure l'aggiornamento incrementale (P3.update, eseguito su una copia) funziona: semplicemente nessuno lo applica allo store reale.
- Il terzo warn, P11, si ripete identico ogni notte: InceptionTime è sotto il riferimento di 0.067–0.079 TSS.
- Rispetto alla notte precedente non è cambiato nessuno stato. P3.update ha impiegato quasi il doppio del tempo: 27.0 min contro 13.9.

## 2. Tabella dei risultati

| | test | min | valori chiave |
|---|---|---:|---|
| ✅ | P0.env | 0.04 | 12 CPU, 24.6 GB RAM, CUDA False, 24.5 GB liberi |
| ✅ | P2.manifest | 0.03 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 66 g fa); NRT 4,746,570 righe (ultimo record **30 g** fa) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi, ultimo 2026-11-10 (**31 g** fa); 3,609 coppie HARP-NOAA |
| ✅ | P9.validation | 0.16 | 25/25 controlli |
| ✅ | P4.labeling | 0.49 | YES su 48,393 (DEF): C 6,689 / M 1,541 / X 145; YES su 43,275 (NRT): C 5,716 / M 1,323 / X 121; 4–5 s ciascuno; 0 violazioni |
| ✅ | P4.determinism | 0.17 | etichette identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2.76 | TSS test 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni; leakage 0 |
| ✅ | P5.nrt_xgb | 1.90 | TSS test 24h 0.6721; 17,457 campioni; leakage 0 |
| ✅ | P5.def_all22 | 4.21 | 22 feature, TSS test 24h **0.7962** |
| ✅ | P7.reproduce | 2.02 | dataset e metriche identici (Δ max 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, re-import saltati 6, import demo rifiutato |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; error box in `compare` |
| ✅ | P1.package_tests | 0.08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.06 | 7 test, 0 falliti (122 s) |
| ✅ | P6.lstm | 18.14 | TSS test 24h 0.5002 (5 epoche, 2 fold) |
| ✅ | P6.inceptiontime | 2.66 | TSS test 24h 0.5063 |
| ✅ | P6.transformer | 7.77 | TSS test 24h 0.5213 |
| ✅ | P6.minirocket | 2.81 | TSS test 24h **0.2106** |
| ✅ | P3.update | 27.00 | GOES +245, harp_noaa +15, DEF +34,824, NRT +38,407 righe |
| ✅ | P6.other_models | 14.73 | 11/11 modelli funzionanti, TSS 3h da 0.0048 a 0.4758 |
| ⚠️ | P11.inceptiontime_full | 100.04 | TSS CV test 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498 (Δ da −0.067 a −0.079) |
| ✅ | P12.store_unchanged | 0.00 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail`. `run.log` termina con `campaign exit code 0`.

Un solo traceback in tutti i log, non bloccante. In `logs/P10.gui_pages.log` Streamlit registra un `pyarrow.lib.ArrowInvalid` e poi applica da solo una conversione automatica:

```
pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
 'Conversion failed for column trn-20261212-201012-01f1 with type object')
```

- **Dove avviene:** la colonna ha per nome l'id di un artefatto di training, e i valori mescolano liste e interi. È compatibile con la tabella di confronto delle configurazioni, `st.dataframe(pd.DataFrame(d))` su `c.pipeline.diff(...)`, in `app/views/experiments.py:151` (lo stesso schema compare in `app/views/models.py:175`). Dal log non si ricava con certezza la pagina; l'ipotesi è `experiments`, in base all'orario.
- **Impatto:** la pagina viene renderizzata comunque.
- **Correzione possibile:** convertire i valori in stringa prima di passarli a `st.dataframe`.
- **Da quanto c'è:** compare in tutte le 18 notti, dal 2026-11-25.
- **Come riprodurlo:** `NIGHTLY_ONLY=P10.gui_pages scripts/nightly/run.sh --quick`.

## 4. Criticità e avvertimenti

**Warn**

- **P2.sharp / P2.goes: lo store è vecchio.**
  - NRT: l'ultimo `T_OBS` è 2026-11-11 22:11 (soglia di warn: 7 giorni). GOES: l'ultimo evento è 2026-11-10 20:23 (soglia: 14 giorni). Le soglie sono in `campaign.py:296` e `campaign.py:346`.
  - DEF arriva al 2026-10-06 (66 giorni): è sotto la sua soglia di 90 giorni, ma ci arriverà tra circa 3 settimane.
  - Il warn non è nuovo: c'è dal 2026-11-25 per NRT e dal 2026-11-26 per GOES, e il ritardo cresce di 1 giorno a notte.
  - P3.update dimostra che l'aggiornamento da JSOC/NOAA funziona. **Azione: eseguire `update_all` sullo store reale.**
- **P11.inceptiontime_full: sotto il riferimento.**
  - La TSS CV test è sotto `REFERENCE_INCEPTIONTIME_TEST_TSS` (`campaign.py:52`) di 0.067–0.079 su tutte e 4 le finestre.
  - I numeri sono identici al millesimo in tutte le notti dal 2026-11-25, quindi si tratta di uno scarto sistematico e non di una regressione.
  - Il commento in `campaign.py:50` descrive il riferimento come "random split, 5 folds, 100 epochs". Il test usa invece lo split della catena DEF (`_split_cfg`, `campaign.py:513`). Dai file non si può stabilire se le due configurazioni coincidano: il riferimento o la configurazione vanno riallineati.
  - Il test ha usato 100 min dei ~360 stimati.

**Sospetti in test passati**

- **P5.def_all22: TSS 24h 0.7962 contro 0.5793 con le feature "clean"** (+0.22, con lo stesso modello e la stessa etichetta). È un salto molto grande. Il test controlla solo che le feature siano 22 (`campaign.py:630`). A differenza di P5.def_xgb non verifica leakage, integrità degli artefatti né soglie di TSS. Merita un controllo: qualche keyword in più potrebbe codificare l'esito o la qualità del patch. Il valore è identico in tutte le notti.
- **P6.minirocket: TSS 24h 0.2106, molto sotto gli altri modelli brevi (0.50–0.52).** A parità di commit oscilla da notte a notte tra 0.2106 e 0.388, mentre LSTM, InceptionTime e Transformer sono identici fino alla quarta cifra. Quindi non è deterministico, malgrado `seed: 42`, e stanotte ha toccato il minimo della serie. Lo stesso vale per ROCKET in P6.other_models (0.0798).
- **P6.other_models, TSS molto bassi:** Autoformer 0.0048, ROCKET 0.0798, LightTS 0.1836. È solo 1 epoca e 1 fold, ma Autoformer è di fatto non informativo.
- **P3.update: 27.0 min, il massimo delle notti registrate** (in precedenza 9.4–21.4 min). Il log dice "Update finished in 1619s". Di questi, DEF ha richiesto 131 s e NRT 782 s; restano circa 700 s per HARP-NOAA e GOES, contro circa 70 s la notte prima. Anche stanotte l'FTP GOES è andato in `TimeoutError` e il download è passato da urllib. La causa più probabile è la rete o il server NOAA (ipotesi).
- **Spazio su disco:** 24.5 GB liberi a inizio notte, 23 GB (89% occupato) al momento del report. Erano 54 GB il 2026-11-25. La cartella di questa notte occupa 5.8 GB. `NIGHTLY_TESTS.md` indica 20–30 GB per una notte completa, e P0 dà warn sotto 20 GB (`campaign.py:225`): siamo vicini alla soglia.
- **Qualità dei dati:**
  - DEF: `LAT_MIN` nullo nel 4.77% delle righe; 268,247 record con patch vuota (in NRT sono 0).
  - GOES: 22 eventi senza picco; 5 eventi con satellite `SDO` e 1 con `////`.
  - NaN nei dataset: 20.6% DEF, 30.7% NRT.
- **P10:** l'error box di `compare` ("comparison NOT valid… different splits") è un messaggio previsto sui dati, non un bug (`campaign.py:715`).
- **Dettagli incompleti:** P5.nrt_xgb non registra il tempo di train+inferenza.

## 5. Confronto con le notti precedenti

Ci sono 17 notti complete precedenti (dal 2026-11-25 al 2026-12-11), più 2 run `_quick`. Il confronto principale è con la notte 2026-12-11, che ha gli stessi commit: package `1b8faac` e GUI `871c1a2`, invariati dal 2026-11-27.

- **Cambi di stato:** nessuno. Tutti i 25 test hanno lo stesso esito.
- **Metriche variate di più di 0.03 TSS:**

| test | 2026-12-11 | 2026-12-12 | Δ |
|---|---:|---:|---:|
| P6.minirocket (24h) | 0.2413 | 0.2106 | −0.031 |
| P6.other_models / ROCKET (3h) | 0.1242 | 0.0798 | −0.044 |

  Tutte le altre metriche (XGBoost, LSTM, InceptionTime, Transformer, P11 e gli altri 9 modelli) sono identiche.
- **Durate cresciute di più del 50%:**
  - P3.update: da 13.92 a 27.00 min (+94%).
  - Dentro P6.other_models, DLinear è passato da 0.5 a 5.5 min, mentre TimesNet è sceso da 5.7 a 0.7 min. La durata totale di P6.other_models è stabile (14.94 → 14.73 min): sembra un rallentamento casuale che si sposta da un modello all'altro.
- **Durata della campagna:** fine alle 23:07:30, contro un intervallo 22:45–23:08 nelle notti precedenti.

## 6. Test saltati

- **P4.legacy:** il database precedente `/data/cornerstone.sqlite` non è presente sulla macchina (è opzionale). Viene saltato in tutte le notti.
- Nessun test è stato saltato per la scadenza, e nessun modello di P6.other_models è stato saltato per il tempo.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato)

| dataset | righe | HARP | periodo | ritardo |
|---|---:|---:|---|---:|
| sharp/DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 → 2026-10-06 | 66 g |
| sharp/NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 → 2026-11-11 | 30 g |
| goes/swpc_events | 33,536 (C 20,647 · M 2,760 · X 155) | — | 2010 → 2026-11-10 | 31 g |
| harp_noaa | 3,609 coppie | — | — | — |

Dopo l'aggiornamento sulla copia (P3.update), le righe diventano: DEF 5,662,977, NRT 4,784,977, GOES 33,781, harp_noaa 3,624.

**Tempi della pipeline** (minuti)

| catena | etichette | dataset | split | train + inferenza |
|---|---:|---:|---:|---:|
| DEF clean (P5.def_xgb) | 0.1 | 0.2 | 0.6 | 1.9 |
| NRT clean (P5.nrt_xgb) | 0.2 | 0.2 | 0.6 | non registrato |
| DEF all22 (P5.def_all22) | 0.1 | 0.6 | 1.0 | non registrato |

Etichettatura singola (P4): 4.2–5.3 s. Aggiornamento dello store: 27.0 min. InceptionTime completo: 1.66 h di training.

**Metriche dei modelli** (TSS sul test, inferenza)

| modello / catena | 3h | 6h | 12h | 24h | val CV 24h |
|---|---:|---:|---:|---:|---:|
| XGBoost DEF clean | 0.5942 | 0.5964 | 0.5811 | 0.5793 | 0.6691 |
| XGBoost NRT clean | — | — | — | 0.6721 | — |
| XGBoost DEF all22 | — | — | — | 0.7962 | — |
| LSTM (5 ep.) | — | — | — | 0.5002 | 0.6062 |
| InceptionTime (5 ep.) | — | — | — | 0.5063 | 0.6144 |
| Transformer (5 ep.) | — | — | — | 0.5213 | 0.6363 |
| MiniRocket | — | — | — | 0.2106 | 0.3869 |
| InceptionTime completo (P11) | 0.5194 | 0.5201 | 0.5314 | 0.4933 | — |
| riferimento P11 (CV test) | 0.610 | 0.588 | 0.590 | 0.569 | — |

Altri modelli (1 epoca, 3h): Informer 0.4758, Reformer 0.4689, Pyraformer 0.4619, TimesNet 0.4568, Nonstationary_Transformer 0.4431, DLinear 0.3677, FEDformer 0.3391, ONEFITSALL 0.2396, LightTS 0.1836, ROCKET 0.0798, Autoformer 0.0048.

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Tasso di YES delle etichette](figures/labels_yes_rate.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Package `cornerstone_db_package`:** `1b8faac4eb0e868698d394064752a31e2ad36af0` (HEAD di `main`, working tree pulito).
- **GUI `cornerstone_gui`:** `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (`main`, working tree pulito).
- **Hardware:** Python 3.10.22, 12 CPU, 24.6 GB di RAM. CUDA non disponibile: torch 2.9.1+cpu, tutti i training su CPU.
- **Librerie:** numpy 2.2.6, pandas 2.3.3, h5py 3.15.1, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0.
- **Disco:** 24.5 GB liberi a inizio notte; 23 GB liberi (197 GB totali, 89% usato) alle 06:30.
- **Immagine Docker:** build OK in 4 s (`build.json`, `ok: true`, 2026-12-12T20:00:05Z). Quasi tutti i layer erano in cache; il package è stato preso da GitHub `main` a `1b8faac`. Unico avviso: buildx non installato ("Docker Compose is configured to build using Bake, but buildx isn't installed"), senza effetti sull'esito.
