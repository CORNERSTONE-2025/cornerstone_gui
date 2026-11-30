# CORNERSTONE — report della notte 2026-11-29

## 1. Esito in breve

- **Verdetto: notte buona, nessun fallimento.** ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (25 test).
- I 3 avvertimenti sono gli stessi delle notti precedenti: data store fermo (NRT: ultimo record 17 giorni fa; GOES: 18 giorni fa) e `P11.inceptiontime_full` sotto il riferimento di circa 0.07 TSS su tutte le finestre.
- Il punto più importante da guardare: il **data store non viene aggiornato dall'11–12 novembre**. `P3.update` dimostra che a monte ci sono dati nuovi (+18,411 record NRT, +158 eventi GOES).
- Da verificare anche: `P5.def_all22` dà TSS 0.7962 contro 0.5793 con le feature "clean". È un salto sospetto (vedi §4).
- La campagna è finita alle **22:48:54**, molto prima della scadenza (06:30). Nessun test è stato saltato per mancanza di tempo.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA False, 36.2 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 53 gg fa); NRT 4,746,570 righe (ultimo record **17 gg** fa) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi; ultimo evento 2026-11-10 (**18 gg**) |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.51 | DEF_M 1,541 YES/48,393; NRT_M 1,323 YES/43,275; ~5 s per configurazione; 0 violazioni |
| ✅ | P4.determinism | 0.18 | etichette identiche (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2.81 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.6721; 17,457 campioni |
| ✅ | P5.def_all22 | 4.31 | 22 feature, test TSS 24h **0.7962** |
| ✅ | P7.reproduce | 2.02 | array e metriche identici (diff. max 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, reimport saltati 6/6 |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; box di errore in `compare` |
| ✅ | P1.package_tests | 0.08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.09 | 7 test, 0 falliti (124 s) |
| ✅ | P6.lstm | 18.19 | test TSS 24h 0.5002 (val 0.6062) |
| ✅ | P6.inceptiontime | 2.71 | test TSS 24h 0.5063 (val 0.6144) |
| ✅ | P6.transformer | 7.72 | test TSS 24h 0.5213 (val 0.6363) |
| ✅ | P6.minirocket | 2.81 | test TSS 24h **0.2928** (val 0.3847) |
| ✅ | P3.update | 13.69 | GOES +158, harp_noaa +13, DEF +24,130, NRT +18,411 |
| ✅ | P6.other_models | 9.62 | 11/11 modelli funzionanti |
| ⚠️ | P11.inceptiontime_full | 99.65 | CV test TSS 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498 (Δ −0.067…−0.079) |
| ✅ | P12.store_unchanged | 0.01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è in stato `fail` stanotte. Il traceback più vicino a un errore è nel log di `P10.gui_pages` (`logs/P10.gui_pages.log`). Non fa fallire il test, ma è comunque un difetto:

```
pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
 'Conversion failed for column trn-20261129-201020-408c with type object')
```

Streamlit lo corregge da solo ("Applying automatic fixes for column types"). A giudicare dagli orari nel log, l'errore compare durante il rendering della pagina `experiments`. La causa probabile è la tabella delle differenze di configurazione, che mescola liste e interi nella stessa colonna: `app/views/experiments.py:151`, `st.dataframe(pd.DataFrame(c.pipeline.diff(aid, other)))`. Potrebbe bastare convertire i valori in stringa. Per riprodurlo: `NIGHTLY_ONLY=P10.gui_pages scripts/nightly/run.sh --quick`. Servono artefatti di training nel workspace, quindi conviene aggiungere anche `P5.def_xgb`.

## 4. Criticità e avvertimenti

- **P2.sharp / P2.goes (warn): data store non aggiornato.**
  - NRT: ultimo record 2026-11-11 22:11 (17 gg; la soglia è 7).
  - DEF: ultimo record 2026-10-06 (53 gg; soglia 90, quindi ancora entro il limite).
  - GOES: ultimo evento 2026-11-10 20:23.
  - L'età cresce di 1 giorno a notte dal 25/11. `P3.update` sulla copia funziona, quindi basta lanciare l'aggiornamento sul data store vero (pagina Data della GUI).
- **P11.inceptiontime_full (warn).** La CV test TSS è ~0.07 sotto il riferimento (`REFERENCE_INCEPTIONTIME_TEST_TSS`, esperimento GUI del 2026-11-12, `scripts/nightly/campaign.py:52`).
  - I valori sono **identici al millesimo in tutte e 5 le notti**: la differenza è sistematica, non una regressione.
  - Il training ha richiesto 1.66 h, mentre `NIGHTLY_TESTS.md` prevede ~5–6 h.
  - Da qui non si può stabilire se la configurazione diverge da quella dell'esperimento di riferimento (epoche effettive, early stopping, split). Conviene confrontare le due configurazioni o aggiornare il riferimento.
- **P5.def_all22: TSS 0.7962 contro 0.5793** della stessa catena con le 17 feature "clean" (+0.22). Il test controlla solo che ci siano 22 feature (`campaign.py:630`), non il TSS. Un guadagno così grande da 5 keyword in più è sospetto: potrebbe esserci un'informazione che "trapela" (per esempio keyword legate all'area o alla posizione della patch). Va verificato quali keyword sono escluse dal set clean e perché.
- **Modelli della famiglia ROCKET.**
  - MiniRocket ha test TSS 0.29 contro ~0.50–0.52 degli altri modelli neurali.
  - ROCKET ha 0.0406 e Autoformer 0.0048 (3h, 1 epoca), praticamente non informativi.
  - ROCKET e MiniRocket sono gli unici con metriche che cambiano da una notte all'altra (ROCKET: 0.0457 / 0.0368 / 0.0843 / 0.0406). Probabilmente non sono deterministici: manca un seed?
- **Divario validation→test** su `P5.def_xgb`: CV val TSS ~0.667, test ~0.586. Il divario è stabile da una notte all'altra.
- **Dati.**
  - DEF: 268,247 record con patch vuota e `LAT_MIN` nullo nel 4.77% dei casi (NRT: 0).
  - GOES: 22 eventi senza picco e 1 satellite con codice `////`.
- **P3.update.** Il collegamento FTP diretto a NOAA va in timeout (`GOES 2026: direct FTP failed (TimeoutError: timed out)`) e il recupero passa da urllib. Succedeva anche il 28/11.
- **P10.gui_pages.** La pagina `compare` mostra un box di errore ("comparison NOT valid — the evaluated samples differ…"). È il comportamento atteso quando si confrontano inferenze non confrontabili; compare ogni notte.
- **Disco.** Restano 36.2 GB liberi (53.9 GB il 25/11, 41.8 il 26/11, 41.2 il 27/11, 36.8 il 28/11). Il piano indica 20–30 GB per notte: il margine si sta riducendo.

## 5. Confronto con le notti precedenti

Notti complete disponibili: 25, 26, 27, 28/11 (esistono anche le run `_quick` del 25 e 26/11, non confrontate).

- **Cambi di stato.** Nessuno rispetto al 28/11: i conteggi sono gli stessi dal 27/11 (21/3/0/1). Storia:
  - `P3.update` era ❌ il 25 e il 26/11 ("exited with code 1") ed è ✅ dal 27/11.
  - `P6.minirocket` era ❌ il 25/11 (`numba` mancante) ed è ✅ dal 26/11.
  - `P6.other_models` era ⚠️ il 25/11 (ROCKET, stesso motivo).
  - `P2.goes` è passato da ✅ (25/11) a ⚠️ dal 26/11 perché il data store invecchia.
- **Metriche (Δ > 0.03 TSS):** solo ROCKET 3h, 0.0843 (28/11) → 0.0406 (−0.044); è rumore, vedi §4. MiniRocket 24h è salito da 0.2809 a 0.2928 (+0.012, sotto soglia). Tutte le altre metriche (XGBoost, LSTM, InceptionTime, Transformer, P11) sono identiche alle notti precedenti.
- **Durate (+50%):** nessun aumento. In calo: `P6.other_models` (14.89 → 9.62 min; TimesNet 5.7 → 0.7 min). `P3.update` è a +13% (12.1 → 13.7 min).
- **Codice:** il package è a `1b8faac` dal 27/11 (prima `984804b`; i test del package sono passati da 27 a 30). La GUI è a `871c1a2` dal 26/11 (prima `8c2362d`; i test unitari GUI sono passati da 44 a 236).

## 6. Test saltati

- `P4.legacy`: `/data/cornerstone.sqlite` non è presente sulla macchina (il vecchio database è opzionale). È saltato in tutte le notti.
- Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato):

| dataset | righe | HARP | periodo |
|---|---|---|---|
| sharp/DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 → 2026-10-06 |
| sharp/NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 → 2026-11-11 |
| goes/swpc_events | 33,536 | — | fino a 2026-11-10 |
| harp_noaa | 3,609 coppie | — | — |

Freschezza: il data store non è aggiornato (§4). L'aggiornamento di prova sulla copia porterebbe DEF a 5,652,283 righe e NRT a 4,764,981.

**Tempi della pipeline (min):**

| catena | etichette | dataset | split | train+inferenza | totale test |
|---|---|---|---|---|---|
| DEF clean (`P5.def_xgb`) | 0.1 | 0.3 | 0.6 | 1.9 | 2.81 |
| NRT clean (`P5.nrt_xgb`) | 0.2 | 0.2 | 0.6 | n.d. | 1.95 |
| DEF all (`P5.def_all22`) | 0.1 | 0.6 | 1.0 | n.d. | 4.31 |

Altri tempi:
- Etichettatura: 4.6–5.6 s per configurazione.
- Aggiornamento: 820 s in totale (DEF 276 s, NRT 480 s).
- Export del bundle: 4.1 s.
- Test di integrazione GUI: 124 s.

**Metriche dei modelli (test TSS, DEF M+, inferenza):**

| modello | 3h | 6h | 12h | 24h | note |
|---|---|---|---|---|---|
| XGBoost, 17 feature | 0.5942 | 0.5964 | 0.5811 | 0.5793 | NRT 24h: 0.6721 |
| XGBoost, 22 feature | — | — | — | 0.7962 | sospetto (§4) |
| LSTM (5 ep, 2 fold) | — | — | — | 0.5002 | 18.2 min |
| InceptionTime (5 ep, 2 fold) | — | — | — | 0.5063 | 2.7 min |
| Transformer (5 ep, 2 fold) | — | — | — | 0.5213 | 7.7 min |
| MiniRocket (5 ep, 2 fold) | — | — | — | 0.2928 | 2.8 min |
| InceptionTime full (100 ep, 5 fold) | 0.5194 | 0.5201 | 0.5314 | 0.4933 | rif. CV 0.61/0.588/0.59/0.569 |

Altri modelli (`P6.other_models`, 1 epoca, 3h), test TSS: Informer 0.4758, Reformer 0.4689, Pyraformer 0.4619, TimesNet 0.4568, Nonstationary_Transformer 0.4431, DLinear 0.3677, FEDformer 0.3391, ONEFITSALL 0.2396, LightTS 0.1836, ROCKET 0.0406, Autoformer 0.0048.

![goes_events_per_year](figures/goes_events_per_year.png)
![labels_yes_rate](figures/labels_yes_rate.png)
![sharp_records_per_month](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Package** `cornerstone_db_package`: `1b8faac4eb0e868698d394064752a31e2ad36af0` (main, pulito).
- **GUI** `cornerstone_gui`: `871c1a2c3917ce7cc7e964bfcf3171c5078347d5` (main, pulito).
- **Hardware:** 12 CPU, 24.6 GB RAM, CUDA non disponibile (torch 2.9.1+cpu), 36.2 GB di disco libero.
- **Software:** Python 3.10.22, numpy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0.
- **Build dell'immagine** (`build.json`): ok in 3 s, terminata alle 20:00:04. Quasi tutti i layer erano in cache; il package è stato preso da GitHub `main` a `1b8faac`. Unico avviso: "Docker Compose is configured to build using Bake, but buildx isn't installed" (innocuo).
- **Orari:** campagna avviata alle 20:00:06 con scadenza alle 06:30. È un orario diverso da quello del cron in `NIGHTLY_TESTS.md` (21:00 / 07:30), probabilmente impostato tramite variabili d'ambiente. Codice di uscita 0.
