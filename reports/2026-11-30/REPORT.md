# CORNERSTONE — rapporto della notte 2026-11-30

## 1. Esito in breve

- **Verdetto: nessun errore.** 25 test: ✅ 21 pass · ⚠️ 3 warn · ❌ 0 fail · ⏭️ 1 skip.
- Il problema principale è il **data store fermo**: l'ultimo record SHARP NRT è del 2026-11-11 (18 giorni prima) e l'ultimo evento GOES del 2026-11-10 (19 giorni prima). `P3.update` dimostra però che l'aggiornamento funziona: sulla copia dello store ha scaricato +19.422 righe NRT e +25.573 DEF.
- `P11.inceptiontime_full` resta sotto il riferimento di 0,067–0,079 TSS su tutte le finestre. Lo scarto è identico, al millesimo, in tutte le notti dal 2026-11-25.
- Lo spazio libero su disco cala di circa 4–5 GB a notte: oggi restano 31,8 GB, contro i 53,9 GB del 2026-11-25.
- La campagna è finita in tempo: è partita alle 20:00:08 e si è chiusa alle 22:51:20, con codice di uscita 0. La scadenza era alle 06:30.

## 2. Tabella dei risultati

| | test | min | valori chiave |
|---|---|---:|---|
| ✅ | P0.env | 0,02 | 12 CPU, 24,6 GB RAM, CUDA no, 31,8 GB liberi |
| ✅ | P2.manifest | 0,01 | 49 file, 652 MB, sha256 tutti verificati |
| ⚠️ | P2.sharp | 0,05 | DEF 5.628.153 righe (fino al 2026-10-06), NRT 4.746.570 righe (fino al 2026-11-11, 18 giorni fa) |
| ⚠️ | P2.goes | 0,00 | 33.536 eventi, ultimo il 2026-11-10 (19 giorni fa); 3.609 coppie HARP-NOAA |
| ✅ | P9.validation | 0,13 | 25/25 controlli |
| ✅ | P4.labeling | 0,52 | M+: DEF 1.541 YES su 48.393, NRT 1.323 YES su 43.275; 4–6 s per etichettatura; 0 violazioni |
| ✅ | P4.determinism | 0,18 | etichette identiche (43.275 righe) |
| ⏭️ | P4.legacy | 0,00 | `/data/cornerstone.sqlite` assente |
| ✅ | P5.def_xgb | 2,86 | TSS test 0,594 / 0,596 / 0,581 / 0,579 (3/6/12/24 h); 21.325 campioni; leakage 0 |
| ✅ | P5.nrt_xgb | 1,95 | TSS test 24 h 0,672; 17.457 campioni; leakage 0 |
| ✅ | P5.def_all22 | 4,31 | 22 feature, TSS test 24 h **0,796** |
| ✅ | P7.reproduce | 2,02 | array e metriche identici (differenza massima 0,0) |
| ✅ | P8.bundle | 0,08 | 6 artefatti, 962,7 MB; la seconda importazione salta i 6 artefatti; l'import demo viene rifiutato |
| ✅ | P10.gui_pages | 0,09 | 11 pagine, 0 eccezioni; box d'errore solo in `compare` |
| ✅ | P1.package_tests | 0,09 | 30 test, 0 falliti |
| ✅ | P1.gui_unit | 0,09 | 236 test, 0 falliti |
| ✅ | P1.gui_integration | 2,10 | 7 test, 0 falliti (124,6 s) |
| ✅ | P6.lstm | 18,19 | TSS test 24 h 0,500 (validazione 0,606) |
| ✅ | P6.inceptiontime | 2,71 | TSS test 24 h 0,506 (validazione 0,614) |
| ✅ | P6.transformer | 7,82 | TSS test 24 h 0,521 (validazione 0,636) |
| ✅ | P6.minirocket | 2,81 | TSS test 24 h **0,271** (validazione 0,410) |
| ✅ | P3.update | 14,94 | GOES +161, HARP-NOAA +14, DEF +25.573, NRT +19.422 |
| ✅ | P6.other_models | 9,67 | 11/11 modelli funzionano |
| ⚠️ | P11.inceptiontime_full | 100,55 | TSS test (media CV) 0,531 / 0,516 / 0,524 / 0,498; Δ rispetto al riferimento da −0,067 a −0,079 |
| ✅ | P12.store_unchanged | 0,01 | 49 file invariati |

## 3. Cosa non funziona

Nessun test è fallito: non ci sono traceback da analizzare. Tutti i log in `logs/` sono puliti, salvo quanto segnalato al §4.

## 4. Criticità e avvertimenti

**Avvertimenti (warn)**

- **`P2.sharp` — store NRT non aggiornato.** L'ultimo `T_OBS` NRT è del 2026-11-11 22:11 e la soglia di allarme è 7 giorni (`scripts/nightly/campaign.py:296`). Anche il DEF arriva solo al 2026-10-06 (54 giorni), ma resta sotto la sua soglia di 90 giorni. Il ritardo cresce di un giorno a notte dal 2026-11-25, quando era di 13 giorni: lo store di produzione non viene aggiornato. Poiché `P3.update` passa, basta lanciare l'aggiornamento reale (`update_all` su `/data/datastore`).
- **`P2.goes` — ultimo evento GOES il 2026-11-10.** Stessa causa. Nel log di `P3.update` il download diretto via FTP va in timeout (`GOES 2026: direct FTP failed (TimeoutError: timed out)`), ma il ripiego via urllib funziona.
- **`P11.inceptiontime_full` — TSS sotto il riferimento.** I valori ottenuti sono 0,531 / 0,516 / 0,524 / 0,498 contro un riferimento di 0,610 / 0,588 / 0,590 / 0,569 (`campaign.py:50-52`, esperimento GUI del 2026-11-12 sullo store del 2026-11-12). Lo store è praticamente lo stesso e il delta è identico in tutte le notti, quindi non si tratta di rumore: lo scarto è sistematico. Probabilmente l'esperimento notturno usa una configurazione diversa da quella del riferimento: `DEFAULT_TRAINING_CONFIG` e lo split di `def_chain` (`campaign.py:850-852`), mentre il commento del riferimento parla di *random split*. Dai file non si può stabilire quale parametro differisca. In alternativa va aggiornato il valore di riferimento.

**Anomalie nei test passati**

- **`P5.def_all22`**: il TSS a 24 h è 0,796, contro 0,579 con le 17 feature "clean" (`CLEAN_FEATURES`, `campaign.py:54-56`), cioè +0,22. Un salto così grande da 5 keyword in più fa sospettare che alcune keyword escluse portino informazione "di comodo" (leakage o artefatti). Il test di leakage sugli HARP risulta comunque a 0. Il valore è stabile da 5 notti.
- **`P6.minirocket`**: il TSS test di 0,271 è molto più basso degli altri modelli neurali (0,50–0,52). Inoltre varia da notte a notte (0,2718, 0,2719, 0,2809, 0,2928, 0,2705), mentre LSTM, InceptionTime e Transformer danno valori identici ogni notte: l'addestramento di MiniRocket non è deterministico.
- **`P6.other_models`**: con 1 epoca, 1 fold e finestra di 3 h, alcuni modelli restano quasi a zero: Autoformer 0,005, ROCKET 0,082, LightTS 0,184, ONEFITSALL 0,240. Il test verifica solo che i modelli girino, quindi non è un errore, ma ROCKET richiede 2,9 min per un TSS di 0,08.
- **`P10.gui_pages`**: nel log compare `pyarrow.lib.ArrowInvalid: Could not convert '["3h", "6h", "12h", "24h"]' with type str: tried to convert to int64 … column trn-20261130-201026-79db`. Streamlit lo corregge da solo e non c'è nessuna eccezione, ma una pagina mostra un dataframe con una colonna dai tipi misti. Dal log non si capisce quale pagina sia. Il messaggio è presente in tutte le notti dal 2026-11-25. Il box d'errore in `compare` ("comparison NOT valid — the evaluated samples differ…") sembra invece il controllo previsto quando si confrontano training su split diversi.
- **Disco**: 31,8 GB liberi. La cartella di questa notte occupa circa 5,8 GB (`workspace/` 5,3 GB e `.cache/` 526 MB). A questo ritmo la soglia di allarme di 20 GB (`campaign.py:226`) verrà superata in circa 3 notti. Conviene ripulire i `workspace/` delle notti vecchie.
- **Qualità dei dati**: nel DEF ci sono 268.247 record con patch vuota e il 4,77 % di `LAT_MIN` nullo (nel NRT sono 0). In GOES ci sono 22 eventi senza picco e satelliti anomali (`////` 1 evento, `SDO` 5 eventi). Sono stabili, ma da tenere presenti.
- **Durata di `P11`**: 100,6 min (1,67 h di training) contro i circa 6 h stimati in `docs/NIGHTLY_TESTS.md`. È coerente con le notti precedenti; la stima nel piano va rivista.

## 5. Confronto con le notti precedenti

Notti disponibili: 2026-11-25, 2026-11-26 (più una `_quick`), 2026-11-27, 2026-11-28 e 2026-11-29.

- **Rispetto al 2026-11-29: nessun cambio di stato**, nessuna metrica spostata di più di 0,03 TSS e nessuna durata cresciuta di più del 50 %.
  - La variazione di TSS più grande è quella di `P6.minirocket`: 0,2928 → 0,2705 (−0,022), dovuta al non determinismo descritto al §4.
  - La variazione di durata più grande è quella di `P3.update`: 13,7 → 14,9 min (+9 %).
- **Andamento della settimana**:
  - `P3.update` era ❌ il 2026-11-25 e il 2026-11-26 (codice di uscita 1) ed è ✅ dal 2026-11-27.
  - `P6.minirocket` era ❌ il 2026-11-25 (`numba` mancante) ed è ✅ dal 2026-11-26.
  - `P6.other_models` era ⚠️ il 2026-11-25 (ROCKET falliva) ed è ✅ dal 2026-11-26.
  - `P2.goes` è passato da ✅ (2026-11-25) a ⚠️ dal 2026-11-26, perché il ritardo dello store ha superato la soglia.
  - Tutte le metriche XGBoost e di LSTM, InceptionTime e Transformer sono identiche in tutte le notti.
  - Le suite di test sono cresciute: package da 27 a 30 test (dal 2026-11-27), GUI unit da 44 a 236 (dal 2026-11-26).
  - Rispetto al 2026-11-25, `P5.def_xgb` e `P7.reproduce` si sono accorciati (da 7,8 a 2,9 min e da 7,0 a 2,0 min).
  - Spazio libero su disco: 53,9 → 42 → 41 → 37 → 36,2 → 31,8 GB.

## 6. Test saltati

- **`P4.legacy`**: il vecchio database `/data/cornerstone.sqlite` non è presente sulla macchina (è opzionale). Per questo il confronto con le tabelle statiche non è stato eseguito (concordanza attesa: NRT 0,9971, DEF 0,9784, `campaign.py:53`).
- Nessun test è stato saltato per la scadenza.

## 7. Dati e prestazioni

**Data store** (`/data/datastore`): 49 file, 652 MB, manifest verificato e invariato a fine notte.

| serie | righe | HARP | dal | al | giorni di ritardo |
|---|---:|---:|---|---|---:|
| SHARP DEF | 5.628.153 | 8.301 | 2010-04-30 | 2026-10-06 | 54 |
| SHARP NRT | 4.746.570 | 10.749 | 2012-09-14 | 2026-11-11 | 18 |
| GOES eventi | 33.536 | — | 2010 | 2026-11-10 | 19 |

**Tempi della pipeline** (min, da `P5.*`):

| catena | etichette | dataset | split | train + inference |
|---|---:|---:|---:|---:|
| DEF M+ (17 feature) | 0,1 | 0,3 | 0,6 | 1,9 |
| NRT M+ | 0,2 | 0,2 | 0,6 | n/d |
| DEF 22 feature | 0,1 | 0,6 | 1,0 | n/d |

Altri tempi:
- `P3.update`: 895 s in totale (DEF 277 s, NRT 547 s).
- Bundle: 4,2 s.
- Etichettatura: 4–6 s per serie e soglia.

**Metriche dei modelli** (TSS sul test, inference):

| modello | dati | 3 h | 6 h | 12 h | 24 h |
|---|---|---:|---:|---:|---:|
| XGBoost | DEF, 17 feature | 0,594 | 0,596 | 0,581 | 0,579 |
| XGBoost | NRT | — | — | — | 0,672 |
| XGBoost | DEF, 22 feature | — | — | — | 0,796 |
| LSTM (5 epoche) | DEF | — | — | — | 0,500 |
| InceptionTime (5 epoche) | DEF | — | — | — | 0,506 |
| Transformer (5 epoche) | DEF | — | — | — | 0,521 |
| MiniRocket | DEF | — | — | — | 0,271 |
| InceptionTime (100 epoche, 5 fold) | DEF | 0,519 | 0,520 | 0,531 | 0,493 |
| *riferimento InceptionTime (media CV)* | DEF | *0,610* | *0,588* | *0,590* | *0,569* |

Per XGBoost DEF la media CV su validazione è 0,67, contro 0,58 sul test: lo scarto validazione/test è di circa 0,08–0,09.

![Eventi GOES per anno](figures/goes_events_per_year.png)
![Frazione di YES nelle etichette](figures/labels_yes_rate.png)
![Record SHARP per mese](figures/sharp_records_per_month.png)

## 8. Ambiente

- **Package** `cornerstone_db_package`: `1b8faac` (branch `main`, pulito).
- **GUI**: `871c1a2` (branch `main`, pulita).
- **Hardware**: Python 3.10.22, 12 CPU, 24,6 GB RAM, nessuna CUDA (`torch 2.9.1+cpu`, `xgboost-cpu 3.1.2`), 31,8 GB liberi sul disco dei risultati.
- **Immagine Docker**: build riuscita in 6 s (`build.json`, `ok: true`, terminata alle 20:00:07 UTC). Il package è stato scaricato da GitHub `main` (`1b8faac`); gli altri layer provenivano dalla cache. È comparso un solo avviso non bloccante: "Docker Compose is configured to build using Bake, but buildx isn't installed".
