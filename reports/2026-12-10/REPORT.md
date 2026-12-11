# CORNERSTONE — rapporto della notte 2026-12-10

## 1. Esito in breve

- **Verdetto: nessun errore.** ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip (25 test). Gli stati sono identici alla notte precedente e i commit non sono cambiati (package `1b8faac`, GUI `871c1a2`).
- **Problema principale:** il data store `/data/datastore` non viene aggiornato da settimane: l'ultimo record NRT ha 28 giorni, l'ultimo evento GOES 29. L'avviso compare tutte le notti dal 2026-11-25 e l'età cresce di un giorno a notte. P3.update dimostra che l'aggiornamento funziona, ma solo su una copia.
- InceptionTime completo (P11) resta più basso del riferimento di 0.067–0.079 TSS, con gli stessi valori tutte le notti.
- Da tenere d'occhio: `P1.gui_integration` è durato 3,4 volte il solito (419 s invece di circa 125 s); lo spazio libero su disco cala di circa 1,9 GB a notte (25,8 GB all'avvio).
- **Tempi:** campagna 20:00:05 → 22:54:39 (circa 2 h 55 min), ampiamente entro la scadenza delle 06:30.

## 2. Tabella dei risultati

| | test | min | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA False, 25.8 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 64 gg fa); NRT 4,746,570 righe (**28 gg**) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi, ultimo 2026-11-10 (**29 gg**) |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.5 | M+: DEF 1,541 YES/48,393, NRT 1,323 YES/43,275; 4–5 s per configurazione |
| ✅ | P4.determinism | 0.18 | 43,275 righe identiche |
| ⏭️ | P4.legacy | 0.0 | manca `/data/cornerstone.sqlite` |
| ✅ | P5.def_xgb | 2.81 | test TSS 3h 0.594 · 6h 0.596 · 12h 0.581 · 24h 0.579; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.672; 17,457 campioni |
| ✅ | P5.def_all22 | 4.31 | 22 feature, test TSS 24h **0.796** |
| ✅ | P7.reproduce | 2.02 | array e metriche identici (differenza massima 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, export/import in 4.2 s |
| ✅ | P10.gui_pages | 0.09 | 11 pagine senza eccezioni; box di errore su `compare` |
| ✅ | P1.package_tests | 0.08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 7.01 | 7 test, 0 falliti, **419.5 s** |
| ✅ | P6.lstm | 18.19 | test TSS 24h 0.500 (val 0.606) |
| ✅ | P6.inceptiontime | 2.66 | test TSS 24h 0.506 (val 0.614) |
| ✅ | P6.transformer | 7.57 | test TSS 24h 0.521 (val 0.636) |
| ✅ | P6.minirocket | 2.81 | test TSS 24h 0.303 (val 0.407) |
| ✅ | P3.update | 9.37 | GOES +231, harp_noaa +15, DEF +33,971, NRT +34,731 (sulla copia) |
| ✅ | P6.other_models | 14.69 | 11/11 modelli funzionano; test TSS 3h tra 0.005 e 0.476 |
| ⚠️ | P11.inceptiontime_full | 99.95 | CV test TSS 3h 0.531 · 6h 0.516 · 12h 0.524 · 24h 0.498; Δ tra −0.067 e −0.079 |
| ✅ | P12.store_unchanged | 0.01 | 49 file invariati |

## 3. Cosa non funziona

**Nessun test in `fail`**: `results.json` non contiene traceback e `run.log` si chiude con `campaign exit code 0`.

C'è però un traceback nel log di un test passato. `logs/P10.gui_pages.log` contiene un'eccezione che Streamlit ha già gestito da sé:

```
pyarrow.lib.ArrowInvalid: ('Could not convert \'["3h", "6h", "12h", "24h"]\' with type str: tried to convert to int64',
'Conversion failed for column trn-20261210-201019-61e6 with type object')
```

Streamlit ha poi applicato la correzione automatica dei tipi ("Applying automatic fixes…"), quindi la pagina non ha sollevato eccezioni. La causa è una tabella con una colonna per ogni training: nella stessa colonna ci sono numeri e liste di finestre, quindi tipi misti. Il log non dice quale pagina la mostri. Non ho trovato la riga nel codice di `app/views`, ma è probabilmente `compare` o `experiments`.

Per riprodurlo: `NIGHTLY_ONLY=P10.gui_pages scripts/nightly/run.sh --quick`

## 4. Criticità e avvertimenti

**Avvisi (`warn`)**

- **P2.sharp / P2.goes — data store fermo.**
  - Ultimo record NRT: 2026-11-11 22:11. Ultimo evento GOES: 2026-11-10. La soglia di avviso per NRT è 7 giorni (`campaign.py:296`).
  - Il 2026-11-25 l'NRT aveva già 13 giorni, quindi lo store di produzione non è mai stato aggiornato durante queste 16 notti.
  - DEF ha 64 giorni: è sotto la sua soglia di 90, ma tra 26 giorni scatterà l'avviso anche lì.
  - Rimedio: lanciare l'aggiornamento vero su `/data/datastore`. P3.update dimostra che funziona: sulla copia aggiunge circa 34 mila righe per serie.
- **P11.inceptiontime_full — TSS sotto il riferimento.**
  - Il riferimento `REFERENCE_INCEPTIONTIME_TEST_TSS = {3h 0.610, 6h 0.588, 12h 0.590, 24h 0.569}` è definito a `campaign.py:52`.
  - Il Δ è identico al millesimo in tutte le notti dal 2026-11-25, anche dopo il cambio di package `984804b` → `1b8faac`. È quindi uno scarto sistematico e deterministico, non rumore.
  - Le spiegazioni possibili sono due: il riferimento proviene da un'altra configurazione (split, dati o feature), oppure c'è una differenza reale da trovare. I file non permettono di stabilire quale.
  - Il training è durato 1.66 h, contro le circa 6 h previste dal piano. Forse per early stopping (patience 20), ma non è verificabile dai file.
  - Per riprodurlo: `NIGHTLY_ONLY=P11.inceptiontime_full scripts/nightly/run.sh`. Non usare `--quick`, perché in modalità quick il test viene saltato.

**Sospetti nei test passati**

- **P5.def_all22: TSS 0.796 contro 0.579 delle feature "clean"** (+0.22, stesso split DEF M+ 24 h). Il guadagno è stabile tutte le notti ed è grande. Il test controlla solo che le feature siano 22 (`campaign.py:630`), senza verificare leakage né l'effetto delle singole keyword. Conviene capire quale keyword escluda la lista `CLEAN_FEATURES` (`campaign.py:54`) e perché porti tanto.
- **P1.gui_integration: 419.5 s.** Nelle 16 notti precedenti ha sempre impiegato tra 120.9 e 125.7 s. Il codice non è cambiato, quindi la causa è probabilmente l'ambiente (carico o I/O). Il log riporta solo `7 passed … in 419.48s` e non dice altro.
- **Disco.**
  - Lo spazio libero è sceso da 53.9 GB (2026-11-25) a 25.8 GB (stamattina `df` dice 24 GB, 88% usato).
  - Questa sola cartella di run occupa 5.8 GB.
  - A questo ritmo, tra circa 3 notti si scende sotto la soglia di 20 GB, che fa scattare l'avviso di P0.env (`campaign.py:225`).
  - Più avanti P3.update rischia lo skip: serve tre volte la dimensione dello store (`campaign.py:817`).
- **Modelli con TSS vicino a zero in P6.other_models:** Autoformer 0.005, ROCKET 0.072, LightTS 0.184. Con 1 epoca e 1 fold non è necessariamente un bug, ma il test controlla solo che il modello giri, non quanto è bravo.
- **MINIROCKET:** test TSS 0.303, il più basso tra i modelli brevi. È anche l'unico modello che non dà lo stesso risultato da una notte all'altra con lo stesso codice: dal 2026-11-26 il TSS è oscillato tra 0.221 e 0.388. Il seed non sembra fissato del tutto.
- **Differenza tra validazione e test:** XGBoost DEF ha val TSS 0.67 e test 0.58; i modelli DL brevi stanno circa 0.1 sotto la validazione.
- **Qualità dei dati.**
  - DEF ha `LAT_MIN` nullo nel 4.77% dei record e 268,247 "empty patch records"; NRT ne ha 0.
  - Valori mancanti nei dataset: 20.6% (DEF) e 30.7% (NRT).
  - GOES ha 22 eventi senza istante di picco e satelliti anomali ("////" 1 evento, "SDO" 5).
  - Gli eventi in P2.goes sono 33,536, ma l'associazione in P4.labeling ne usa 33,525. Le 11 di differenza non sono spiegate nei file.
- **P10:** la pagina `compare` mostra "comparison NOT valid — the evaluated samples differ…". È coerente con il confronto di artefatti diversi; il test passa.
- **P3.update:** il download FTP diretto di GOES va in timeout tutte le notti (`TimeoutError`). Il fallback via urllib funziona.

## 5. Confronto con le notti precedenti

Ho trovato 17 run precedenti: 15 notturni (2026-11-25 → 2026-12-09) e 2 `_quick`.

- **Cambi di stato rispetto al 2026-12-09:** nessuno. Gli ultimi `fail` risalgono al 2026-11-26 (P3.update, exit code 1). Il 2026-11-25 erano falliti anche P6.minirocket (mancava `numba`) e ROCKET in P6.other_models. Dal 2026-11-27 non ci sono più `fail`.
- **Metriche con scarto superiore a 0.03 TSS:** solo ROCKET (P6.other_models, 3h), da 0.031 a 0.072 (+0.041). MINIROCKET è salito di 0.027, sotto soglia. Tutte le altre metriche, inclusi XGBoost, DL brevi e P11, sono identiche al 2026-12-09.
- **Durate cresciute di oltre il 50%:**
  - `P1.gui_integration`: da 2.11 a 7.01 min (+232%).
  - FEDformer in P6.other_models: da 0.7 a 5.7 min. Però un modello diverso ogni notte impiega circa 5.6 min (il 2026-12-09 era Reformer), quindi sembra un picco ricorrente e non legato al modello.
- **Durate in calo:**
  - `P5.def_xgb`: da 7.82 a 2.81 min, perché il 2026-12-09 lo split aveva impiegato 5.6 min invece di 0.6.
  - `P3.update`: da 18.7 a 9.4 min. Varia molto con la rete: tra 10.1 e 21.4 min nelle notti precedenti.

## 6. Test saltati

- **P4.legacy:** `/data/cornerstone.sqlite` (il database precedente) non è presente su questa macchina. È opzionale ed è saltato in tutte le notti.
- Nessun test è stato saltato per la scadenza: la campagna è finita alle 22:54, con più di 7 h di margine.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, 49 file, 652 MB, manifest verificato, invariato a fine campagna)

| dataset | righe | HARP | intervallo | età ultimo dato |
|---|---|---|---|---|
| sharp/DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 → 2026-10-06 | 64 gg |
| sharp/NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 → 2026-11-11 | 28 gg |
| goes/swpc_events | 33,536 (C 20,647 · M 2,760 · X 155) | — | 2010 → 2026-11-10 | 29 gg |
| harp_noaa | 3,609 coppie | — | — | — |

**Tempi della pipeline** (in minuti)

| catena | labels | dataset | split | train+inferenza |
|---|---|---|---|---|
| DEF clean (P5.def_xgb) | 0.1 | 0.3 | 0.6 | 1.9 |
| NRT clean (P5.nrt_xgb) | 0.2 | 0.2 | 0.6 | n.d. |
| DEF all22 (P5.def_all22) | 0.1 | 0.6 | 1.0 | n.d. |

Altri tempi:
- Labeling: 4.3–5.4 s per configurazione.
- Bundle: 4.2 s per 962.7 MB.
- Update da JSOC/NOAA: 560 s in totale (DEF 118 s, NRT 391 s).
- InceptionTime completo: 1.66 h.

**Metriche dei modelli** (TSS sul test, inferenza)

| modello | setup | 3h | 6h | 12h | 24h |
|---|---|---|---|---|---|
| XGBoost DEF clean | 5 fold | 0.594 | 0.596 | 0.581 | 0.579 |
| XGBoost NRT clean | 5 fold | — | — | — | 0.672 |
| XGBoost DEF all22 | 5 fold | — | — | — | 0.796 |
| InceptionTime | 100 epoche, 5 fold | 0.519 | 0.520 | 0.531 | 0.493 |
| LSTM / InceptionTime / Transformer / MiniRocket | 5 epoche, 2 fold | — | — | — | 0.500 / 0.506 / 0.521 / 0.303 |
| migliori di P6.other_models | 1 epoca, 1 fold | Informer 0.476, Reformer 0.469, Pyraformer 0.462 | | | |

**Figure**

![SHARP records per month](figures/sharp_records_per_month.png)
![GOES events per year](figures/goes_events_per_year.png)
![Labels YES rate](figures/labels_yes_rate.png)

## 8. Ambiente

- **Commit:**
  - package `cornerstone_db_package` `1b8faac4eb0e` (main, pulito);
  - GUI `cornerstone_gui` `871c1a2c3917` (main, pulito; `git pull`: "Already up to date").
  - Sono gli stessi commit dal 2026-11-27.
- **Hardware:** 12 CPU, 24.6 GB di RAM, nessuna GPU (CUDA False, `torch 2.9.1+cpu`).
- **Software:** Python 3.10.22; numpy 2.2.6, pandas 2.3.3, h5py 3.15.1, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0, clearml 2.0.2.
- **Disco:** 25.8 GB liberi all'avvio; stamattina 24 GB liberi su 197 GB (88% usato). La cartella del run occupa 5.8 GB.
- **Immagine Docker** (`build.json`):
  - build `ok`, durata 3 s, finita alle 20:00:04;
  - tutti i layer erano in cache tranne il fetch del package (main = `1b8faac`) e la copia del codice GUI;
  - avviso non bloccante: "buildx isn't installed".
