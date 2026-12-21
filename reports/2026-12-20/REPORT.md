# CORNERSTONE — report della notte 2026-12-20

## 1. Esito in breve

- **Verdetto: pipeline sana, aggiornamento dati fallito.** 25 test: ✅ 20 pass · ⚠️ 3 warn · ❌ 1 fail · ⏭️ 1 skip.
- Il solo fallimento è **P3.update**: JSOC ha risposto HTTP 503 (più read timeout del proxy) per tutta la notte, il sotto-processo è stato ucciso dopo 120 min (exit code -1). Le notti dal 2026-11-27 al 2026-12-19 era sempre `pass` (9–27 min). La causa è esterna, non una regressione del codice (commit invariati rispetto al 2026-12-19).
- Il data store `/data/datastore` è sempre più vecchio: ultimo record NRT di 38 giorni fa, DEF di 74, ultimo evento GOES di 39.
- Labeling, dataset, split, XGBoost, modelli NN, bundle, GUI e suite di test: tutto `pass`, con metriche identiche alla notte precedente.
- La campagna è finita alle **00:40**, ben prima della scadenza delle 06:30; nessun test è stato saltato per mancanza di tempo.

## 2. Tabella dei risultati

| | test | durata (min) | numeri chiave |
|---|---|---|---|
| ✅ | P0.env | 0.02 | 12 CPU, 24.6 GB RAM, CUDA False, 20.0 GB liberi |
| ✅ | P2.manifest | 0.01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0.05 | DEF 5,628,153 righe (ultimo record 74 gg fa); NRT 4,746,570 righe (38 gg fa) |
| ⚠️ | P2.goes | 0.00 | 33,536 eventi; ultimo 2026-11-10 20:23 (39 gg fa) |
| ✅ | P9.validation | 0.13 | 25/25 controlli |
| ✅ | P4.labeling | 0.51 | DEF M: 1,541 YES/48,393; NRT M: 1,323 YES/43,275; 4–6 s per etichettatura; 0 violazioni |
| ✅ | P4.determinism | 0.18 | identico (43,275 righe) |
| ⏭️ | P4.legacy | 0.00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2.81 | test TSS 3h 0.5942 · 6h 0.5964 · 12h 0.5811 · 24h 0.5793; 21,325 campioni |
| ✅ | P5.nrt_xgb | 1.95 | test TSS 24h 0.6721; 17,457 campioni |
| ✅ | P5.def_all22 | 4.31 | 22 feature, test TSS 24h **0.7962** |
| ✅ | P7.reproduce | 2.02 | dataset e metriche identici (diff. max 0.0) |
| ✅ | P8.bundle | 0.07 | 6 artefatti, 962.7 MB, re-import: 6 saltati |
| ✅ | P10.gui_pages | 0.09 | 11 pagine, 0 eccezioni; box di errore in `compare` |
| ✅ | P1.package_tests | 0.08 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0.09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2.09 | 7 test, 0 falliti (124 s) |
| ✅ | P6.lstm | 18.04 | test TSS 24h 0.5002 (val CV 0.6062) |
| ✅ | P6.inceptiontime | 2.66 | test TSS 24h 0.5063 (val CV 0.6144) |
| ✅ | P6.transformer | 7.62 | test TSS 24h 0.5213 (val CV 0.6363) |
| ✅ | P6.minirocket | 2.81 | test TSS 24h **0.2659** (val CV 0.381) |
| ❌ | P3.update | 120.01 | exit code -1 (timeout); GOES +286, harp_noaa +31, SHARP DEF/NRT +0 |
| ✅ | P6.other_models | 14.03 | 11/11 modelli funzionanti; test TSS 3h da 0.0048 a 0.4758 |
| ⚠️ | P11.inceptiontime_full | 100.3 | test TSS CV 3h 0.531 · 6h 0.5164 · 12h 0.5235 · 24h 0.4979 (Δ da -0.067 a -0.079) |
| ✅ | P12.store_unchanged | 0.00 | 49 file invariati |

## 3. Cosa non funziona

### ❌ P3.update — aggiornamento incrementale da JSOC/NOAA (sulla copia dello store)

**Cosa è successo** (`logs/P3.update.log`):
- `harp_noaa` e `goes` sono andati a buon fine. GOES via FTP diretto è andato in timeout (`direct FTP failed (TimeoutError: timed out)`), poi il download è riuscito con il fallback urllib: 2,963 eventi 2026. Righe: GOES 33,536 → 33,822, harp_noaa 3,609 → 3,640.
- `sharp_DEF`: tutte e 4 le richieste (HARP 15000–15399, ultimo HARP JSOC 15338) hanno ricevuto `HTTP 503`, più un `HTTPConnectionPool(host='10.251.100.249', port=3128): Read timed out. (read timeout=900)`. Riga 26 del log:
  ```
  !! sharp_DEF failed: JsocError: DEF HARP 15200-15299: HTTP 503 for hmi.sharp_720s[15200-15299][] (after 5 retries)
  ```
- `sharp_NRT` (ultimo HARP 14305; 2 blocchi, 14 richieste): solo 503 e read timeout. Il processo è stato terminato prima della fine:
  ```
  NRT HARP 13600-13699: HTTP 503 for hmi.sharp_720s_nrt[13600-13699][]; retry in 300s
  !! timeout after 120 min
  ```
  Non c'è traceback Python, perché il processo è stato ucciso da `subprocess.TimeoutExpired`.

**Causa probabile.** In primo luogo indisponibilità di JSOC `show_info` (503) e/o del proxy `10.251.100.249:3128`: è un fattore esterno, perché codice e commit sono gli stessi della notte del 2026-12-19, quando il test era `pass` in 9.8 min. Due dettagli del codice spiegano perché il fallimento è arrivato al timeout invece di chiudersi in fretta:
- `cornerstone_db_package/cornerstone/data/jsoc.py:32-34`: `TIMEOUT_S = 900`, `RETRIES = 5`, `BACKOFF_S = (10, 30, 90, 180, 300)`. Nel caso peggiore una singola richiesta può occupare 6 × 900 s + 610 s ≈ 100 min. Con `WORKERS = 3` (`jsoc.py:31`) e 14 richieste NRT, il limite di 120 min non basta.
- `jsoc.py:77-88` (`fetch_range_retry`) ritenta allo stesso modo sia i 503 sia i timeout, e non c'è un circuit breaker che fermi la sorgente quando tutte le richieste falliscono.
- Lato campagna: il limite è `min(120, …)` in `scripts/nightly/campaign.py:827`, e il valore -1 viene da `campaign.py:166-168`.
- `update.py:36-38` ha registrato correttamente il fallimento di DEF ed è passato a NRT, come previsto.

**Come riprodurre:**
```
NIGHTLY_ONLY=P3.update scripts/nightly/run.sh
```
Senza `--quick`, perché in quick mode le sorgenti sono solo `harp_noaa,goes` (`campaign.py:822`) e la parte SHARP non verrebbe eseguita. Oppure direttamente:
```
python -c "import sys; from cornerstone.data import DataStore; from cornerstone.data.update import update_all; update_all(DataStore(sys.argv[1]), sources=['sharp_DEF','sharp_NRT'])" <copia_dello_store>
```
Conviene prima verificare se JSOC risponde (`http://jsoc.stanford.edu/cgi-bin/ajax/show_info?ds=hmi.sharp_720s[$]&q=1&key=HARPNUM`) e controllare il proxy.

## 4. Criticità e avvertimenti

- **⚠️ P2.sharp / P2.goes — store non aggiornato.** Ultimi dati: DEF 2026-10-06, NRT 2026-11-11, GOES 2026-11-10. Lo store ha gli stessi 49 file e le stesse righe ogni notte, e l'età cresce di un giorno a notte (ieri 37/38 gg). Il motivo è che P3.update lavora su una copia, che poi viene cancellata (`campaign.py:819-833`). Fino al 2026-12-19 la copia guadagnava circa 53k righe DEF e 44k NRT, ma lo store reale non viene mai aggiornato. Va lanciato un aggiornamento sullo store vero. Inoltre JSOC dichiara ultimo HARP 15338 (DEF) e 14305 (NRT), mentre nello store `harp_max` è 15222 e 14198.
- **⚠️ P11.inceptiontime_full — TSS sotto il riferimento** di circa 0.07 su tutte le finestre. Il delta è identico, alla terza cifra, in tutte le notti complete dal 2026-11-25. Non è quindi un peggioramento recente: è uno scarto sistematico rispetto al riferimento (`campaign.py:50-52`, esperimento GUI del 2026-11-12, "random split"). Dai file non si può stabilire se la differenza venga dallo split o dalla configurazione. Il riferimento o il setup del test andrebbero riallineati. Anche l'inferenza dà valori bassi: 24h 0.4933.
- **P5.def_all22: TSS 24h 0.7962 contro 0.5793 con le 17 feature "clean"** (+0.22). È un valore molto lontano da tutti gli altri modelli. Le 5 keyword escluse da `CLEAN_FEATURES` (`campaign.py:54-56`) potrebbero portare informazione non lecita (leakage). Il test verifica solo che le feature siano 22 (`campaign.py:630`), quindi passa comunque.
- **Modelli con TSS molto basso** (pur `pass`): MINIROCKET 0.2659; nel run a 1 epoca Autoformer 0.0048, ROCKET 0.0583, LightTS 0.1836. Con training così corti il dato è poco indicativo, ma Autoformer è praticamente casuale.
- **MINIROCKET non è deterministico**: TSS 24h 0.2217 / 0.2563 / 0.2485 / 0.2653 / 0.2569 / 0.2659 dal 2026-12-15 al 2026-12-20, contro valori costanti per gli altri modelli NN.
- **Divario val/test nei NN**: LSTM 0.606 contro 0.500, Transformer 0.636 contro 0.521. XGBoost: CV val 0.669, test 0.579.
- **P10.gui_pages**: nessuna eccezione, ma `compare` mostra un box d'errore ("comparison NOT valid — the evaluated samples differ; different inference sources; different splits…"), plausibile con gli artefatti eterogenei della notte. Il log contiene anche un `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64` sulla colonna `trn-20261220-201021-d317`: Streamlit lo corregge da solo, ma indica un DataFrame con colonne a tipi misti. Dal log non si capisce con certezza quale pagina lo produca.
- **Qualità dati**: DEF `LAT_MIN` null 4.77% e 268,247 record a patch vuota (NRT 0). NaN nei dataset: 20.6% DEF, 30.7% NRT. GOES: 22 eventi senza picco, satellite `////` (1) e `SDO` (5). L'associazione NRT lascia 4,708 eventi non associati, contro 1,114 in DEF.
- **Durate**: P6.lstm 18 min è il test breve più lungo, ma è in linea con le notti precedenti. P3.update 120 min (vedi sopra).
- **Disco**: 20.0 GB liberi (20.6 ieri). Un bundle P8 pesa circa 1 GB.
- **Autenticazione del job di report** (`report.log`): "this sign-in can end at any time from now until 2026-12-23… use claude setup-token for unattended jobs". Il report automatico potrebbe smettere di funzionare entro il 2026-12-23.
- `run.log`: avviso Docker Compose "configured to build using Bake, but buildx isn't installed" (innocuo).

## 5. Confronto con le notti precedenti

Notti disponibili: dal 2026-11-25 al 2026-12-19 (più due run `_quick`). Confronto principale con il 2026-12-19, con stessi commit di package e GUI.

| test | 2026-12-19 | 2026-12-20 | nota |
|---|---|---|---|
| P3.update | ✅ 9.83 min | ❌ 120.01 min | **cambio di stato**; durata +1121%. In passato era fallito solo il 2026-11-25/26 (exit code 1, 10–18 min) |
| P5.def_xgb | 7.87 min (train+infer 6.9) | 2.81 min (1.9) | torna ai valori del 2026-12-15/18 |
| P6.inceptiontime | 7.72 min | 2.66 min | anche il 2026-12-16 era 7.7: rallentamenti intermittenti, non una regressione |
| P6.minirocket TSS 24h | 0.2569 | 0.2659 | Δ +0.009; contro il 2026-12-15 (0.2217) Δ +0.044 (non determinismo) |
| P6.other_models ROCKET TSS 3h | 0.0755 | 0.0583 | Δ -0.017 |

- Tutti gli altri stati sono invariati rispetto al 2026-12-19: ⚠️ su P2.sharp, P2.goes e P11, ⏭️ su P4.legacy. Dal 2026-11-27 al 2026-12-19 ogni notte ha avuto esattamente 4 esiti non-pass; stanotte sono 5, il quinto è P3.update.
- Tutte le altre metriche (XGBoost DEF/NRT/all22, LSTM, InceptionTime, Transformer, P11) sono identiche.
- Nessuna metrica si è mossa di più di 0.03 TSS rispetto a ieri.
- Nessun'altra durata è cresciuta di più del 50%.

## 6. Test saltati

- **P4.legacy**: `/data/cornerstone.sqlite not present on this machine (the former database is optional)`. Manca il vecchio database e quindi il confronto con le tabelle statiche non si può fare. Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`, con manifest): 49 file, 652 MB, integrità sha256 OK, invariato dopo i test (P12).

| serie | righe | HARP | intervallo | età ultimo dato |
|---|---|---|---|---|
| SHARP DEF | 5,628,153 | 8,301 (max 15222) | 2010-04-30 → 2026-10-06 | 74 gg |
| SHARP NRT | 4,746,570 | 10,749 (max 14198) | 2012-09-14 → 2026-11-11 | 38 gg |
| GOES eventi | 33,536 (C 20,647 · M 2,760 · X 155) | — | 2010 → 2026-11-10 | 39 gg |
| HARP–NOAA | 3,609 coppie | — | — | — |

**Tempi della pipeline** (min):

| catena | label | dataset | split | train+inferenza |
|---|---|---|---|---|
| DEF M+ (P5.def_xgb) | 0.1 | 0.3 | 0.6 | 1.9 |
| NRT M+ (P5.nrt_xgb) | 0.2 | 0.2 | 0.6 | n.d. |
| DEF all22 | 0.1 | 0.6 | 1.0 | n.d. |

Labeling singolo: 4.4–5.5 s. Bundle export+import: 3.9 s. InceptionTime completo: 1.67 h.

**Metriche dei modelli** (test TSS, M+, DEF salvo indicazione):

| modello | 3h | 6h | 12h | 24h |
|---|---|---|---|---|
| XGBoost (17 feature, inferenza) | 0.5942 | 0.5964 | 0.5811 | 0.5793 |
| XGBoost NRT | — | — | — | 0.6721 |
| XGBoost 22 feature | — | — | — | 0.7962 |
| InceptionTime completo (CV test) | 0.531 | 0.5164 | 0.5235 | 0.4979 |
| riferimento InceptionTime | 0.610 | 0.588 | 0.590 | 0.569 |
| LSTM / InceptionTime / Transformer / MiniRocket (5 epoche) | — | — | — | 0.5002 / 0.5063 / 0.5213 / 0.2659 |

Figure:

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Frazione di YES nelle etichette](figures/labels_yes_rate.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Package** `cornerstone_db_package` `1b8faac4eb0e` (HEAD di `main`, pulito). **GUI** `871c1a2c3917` (`main`, pulito). Entrambi invariati rispetto al 2026-12-19.
- **Hardware**: 12 CPU, 24.6 GB RAM, CUDA non disponibile (torch `2.9.1+cpu`). Disco: 20.0 GB liberi.
- **Software**: Python 3.10.22, numpy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, xgboost-cpu 3.1.2, sktime 0.39.0, h5py 3.15.1.
- **Build immagine Docker**: OK in 3 s (`build.json`, terminata alle 20:00:05). Quasi tutto da cache: package clonato da GitHub `main` @ `1b8faac`, immagine `cornerstone-gui:latest` (`sha256:2cbdd03b…`).
- **Orari**: avvio 20:00:06, fine 00:40:00, scadenza 06:30; `campaign exit code 0`.
