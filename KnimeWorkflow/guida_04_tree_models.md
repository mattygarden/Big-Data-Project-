# 04 Tree Models in KNIME: guida

Il workflow traduce `04_Tree_Models.ipynb` usando esclusivamente nodi nativi KNIME. Il dataset è `SBA_clean_knime.csv`, prodotto da `01_Data_Cleaning_flow`: 478.956 prestiti e 17 colonne. Non serve eseguire i workflow 02 e 03 per prepararlo.

File: `04_Tree_Models_flow.knwf`.

**Collaudo completato il 1 dicembre 2026 in KNIME 5.12.1:** tutti i metanodi sono stati eseguiti e salvati, con 48 tabelle CSV prodotte. Sono stati verificati numerosità, metriche, selezione della profondità, permutation importance e confronti what-if. Gli scostamenti dalle tolleranze numeriche del notebook sono dichiarati sotto. L’archivio condivisibile contiene i nodi resettati e le 48 tabelle del collaudo; la copia nel workspace locale conserva invece modelli e risultati eseguiti.

## Struttura

| Metanodo | Contenuto |
|---|---|
| `0_Preparation` | CSV Reader; LogAmount; Default_cat; DefaultPct; fasce di importo e tasso; filtro dei 13 input del modello |
| `1_Rate_tables` | Cinque Pivot dei tassi osservati e delle numerosità; mediana del tasso per anno; default medio complessivo |
| `2_Split` | Train 60%, validation 20%, test 20%; stratificazione su Default_cat; seed 42 |
| `4_Logistic` | Regressione logistica IRLS, categoria di riferimento 0; metriche su validation |
| `5_Tree_depth3` | Un solo albero CART, profondità 3, minimo 1.000 prestiti per figlio; metriche e tabella delle foglie |
| `6_Tree_depth_curve` | Loop sulle profondità 2, 3, 4, 5, 6, 8, 10, 12, 15, 20; curva train/validation e selezione della migliore profondità |
| `7_Random_forest` | 100 alberi, bootstrap, radice quadrata degli attributi a ogni nodo, minimo 50 prestiti per figlio |
| `8_Gradient_boosting` | 300 alberi, profondità 5, learning rate 0,05, minimo 100 prestiti per figlio |
| `9_Boosting_depth_sweep` | Loop con i cinque set di parametri del notebook; confronto con logistica e boosting di profondità 5 |
| `10_Test_comparison` | Cinque predittori concatenati sul test; ROC Curve, tabella delle metriche e grafico AUC |
| `11_Permutation_importance` | Campione test di 50.000 prestiti, 13 variabili × 5 rimescolamenti; perdita media di AUC |
| `12_What_if` | Q1 franchising; Q2 garanzie; Q3 canali; Q4 modello senza tasso; Q5 finanziatori; Q6 tasso per anno e modello con spread |
| `13_Confusion_and_errors` | Matrici di confusione per cinque modelli alla soglia 0,5; confronto forest/boosting con soglie dalla validation; profili di falsi positivi e negativi |
| `14_Threshold_comparison` | Curve complete delle soglie sulla validation; selezione con limiti FPR 5/10/15/20%; confronto e matrici sul test con soglie fissate |

`Evaluate`, presente nei rami di valutazione, calcola ROC AUC, average precision (`PR_AUC`) e quota dei default intercettata nel 10% con rischio più alto. È un componente nativo riutilizzato nei 17 rami di valutazione.

Le probabilità uguali sono raggruppate: ROC AUC assegna metà peso ai pareggi; average precision usa le soglie dei punteggi distinti. Se il confine del 10% attraversa un gruppo a pari probabilità, la cattura è ripartita proporzionalmente. Questo rende le metriche riproducibili anche per l'albero poco profondo.

Gli input sono LogAmount, InitialInterestRate, ApprovalFY, IsFranchise, IsRevolver, HasCollateral, ChannelGroup, LenderType, FixedorVariableInterestInd, Sector, BusinessType, BusinessAgeNew e BorrState. Il target è la stringa `Default_cat`. `Default`, `DefaultPct`, LocationID e GuaranteedPct sono esclusi dai learner. I nodi gestiscono direttamente le categorie, senza one-hot encoding separato.

## Come usarlo

Sul Mac del collaudo il workspace locale è `/Users/matteogiardina/knime-tree-workspace`: contiene il workflow eseguito e il CSV pulito nella cartella superiore. L’archivio `.knwf` nel repository serve per importarlo e condividerlo.

1. Importa il file `.knwf` nello spazio locale di KNIME 5.12.
2. Copia `SBA_clean_knime.csv` nella cartella del workspace, accanto alla cartella del workflow importato. Il lettore usa `knime://knime.workflow/../SBA_clean_knime.csv`, come il workflow 03. In alternativa seleziona il CSV nel CSV Reader dentro `0_Preparation`; LocationID deve restare String e il limite di righe deve essere disattivato.
3. Apri `0_Preparation` e controlla 478.956 righe. La tabella per i modelli deve contenere 13 input più Default_cat.
4. Esegui con **Execute all**. Sono presenti collegamenti di controllo che avviano in sequenza i calcoli più pesanti: modelli, test, permutazioni, what-if e infine sweep. Evita di rimuoverli: su questo Mac il calcolo simultaneo superava la memoria. I rami più lenti sono i 65 rimescolamenti, lo sweep del boosting e Q6a. Attendi la fine prima di salvare o esportare.
5. Apri **Table View**, **Bar Chart**, **Line Plot** e **ROC Curve** nei singoli metanodi. I CSV delle tabelle sono scritti nella sottocartella `results` del workflow.
6. Leggi la profondità selezionata nella curva di `6_Tree_depth_curve`. In `5_Tree_depth3`, la tabella delle foglie riporta prestiti e default percentuale; la vista del learner permette di leggere le condizioni dei rami.
7. Per Q1 e Q2, `Difference_pp` è rispettivamente franchising 1−0 e garanzia 1−0, in punti percentuali. In Q6a la tabella finale confronta 10% e 4% per ogni anno.
8. In Q5 apri la vista Crosstab LenderType × ChannelGroup e visualizza le percentuali per riga. In Q6b le mediane annuali vengono calcolate sul solo training set e applicate separatamente a train e test.

9. Apri `13_Confusion_and_errors` per le matrici: `Actual=1` indica default e `Predicted_1_default` indica prestiti segnalati. `Classification metrics` confronta 7 scenari. Nei rami `RF_validation_top10` e `GB_validation_top10`, le soglie derivano dal 10% superiore della validation e vengono applicate al test senza ottimizzazione. Le viste degli errori mostrano i singoli FP e FN; i metanodi `Errors_by_...` li confrontano per gruppo. Una precisione pari a `-1` nelle tabelle indica che non esistono segnalazioni e il rapporto non è definito.

10. Apri `14_Threshold_comparison`: `RF_validation_curve` e `GB_validation_curve` calcolano le metriche per ogni punteggio distinto; `...select_on_validation` sceglie quattro soglie per massimizzare recall sotto limiti FPR 5/10/15/20%. `...frozen_test` applica le soglie senza modificarle e mostra un grafico di recall, precisione e quota segnalata. `Max_FPR_pct` è il limite sulla validation, non una garanzia sul test. `Additional_TP_vs_top10` e `Additional_FP_vs_top10` confrontano ogni scenario con il precedente budget di segnalazioni del 10%; `Extra_FP_per_extra_TP=-1` indica che non ci sono veri positivi aggiuntivi.

Le otto foglie dell’albero nativo sono le seguenti. Le soglie sono arrotondate qui; la vista del learner conserva i valori completi. Le numerosità coincidono con `leaves_depth3.csv`.

| Regola | Prestiti train | Default |
|---|---:|---:|
| Tasso ≤ 5,9005% e LogAmount ≤ 5,639536 (importo circa $436.050) | 68.729 | 3,48% |
| Tasso ≤ 5,9005% e importo sopra tale soglia | 32.977 | 1,80% |
| Tasso > 5,9005% e ≤ 6,991%; canale Mission o Small-loan | 10.603 | 9,62% |
| Stesso intervallo di tasso; altri canali | 79.154 | 5,09% |
| Tasso > 6,991%; Mission; senza garanzia | 3.953 | 19,18% |
| Tasso > 6,991%; Mission; con garanzia | 2.962 | 10,13% |
| Tasso > 6,991%; altri canali; stato fuori dal gruppo G | 55.185 | 9,68% |
| Tasso > 6,991%; altri canali; stato nel gruppo G | 33.810 | 6,27% |

Gruppo G di `BorrState`: ME, PA, IN, MI, NC, OH, MN, WI, CO, VT, PR, WA, UT, NM, ID, NH, MS, LA, TN, OR, WV, HI, RI, MT, WY, IA, NE, DE, OK, SD, KS, AK, DC. Il primo split è sul tasso; seguono importo, canale, garanzia e gruppi di stati. KNIME può dividere insieme più categorie, perciò le regole differiscono da quelle dell’albero one-hot del notebook.

## Risultati attesi

Il CSV prodotto da 01 è stato verificato: **478.956 righe, 17 colonne, nessun valore mancante, 27.594 default, tasso 5,7613%**. La prima divisione produce 287.373 righe di training. Validation e test devono avere circa 95.791 e 95.792 righe, con lo stesso tasso di default.

Risultati del collaudo KNIME 5.12.1 sul test (95.792 righe):

| Modello | AUC test KNIME | PR AUC | Capture@10% |
|---|---:|---:|---:|
| Logistic regression | 0.6882 | 0.1185 | 24.5878 |
| Tree depth 3 | 0.6515 | 0.0922 | 19.2483 |
| Best tree | 0.6849 | 0.1217 | 25.7557 |
| Random forest | 0.7237 | 0.1510 | 30.3135 |
| Gradient boosting | 0.7205 | 0.1456 | 29.4437 |

Le cinque AUC della vista nativa ROC Curve coincidono con Evaluate alla precisione mostrata: 0,688 / 0,652 / 0,685 / 0,724 / 0,720, quindi entro ±0,001. La migliore profondità selezionata su validation è **8**. Forest e boosting superano logistica e albero; l’albero di profondità 3 è il più debole.

Differenze da dichiarare rispetto alle tolleranze del riferimento: PR AUC test della forest 0,151 anziché 0,137; AUC validation del miglior albero 0,6733 anziché 0,684 (scarto 0,0107); capture validation della logistica 22,83% anziché 24,9% e del miglior albero 23,48% anziché 25,6%. I restanti valori delle cinque righe test rispettano le tolleranze. Le differenze riflettono split e algoritmi nativi diversi; non sono stati scelti parametri sul test per avvicinare i numeri.

Valori di riferimento del notebook:

| Modello | AUC validation | AUC test | PR AUC test | Capture@10% test |
|---|---:|---:|---:|---:|
| Regressione logistica | 0,680 | 0,682 | 0,113 | 23,6% |
| Albero profondità 3 | 0,645 | 0,649 | 0,091 | 18,8% |
| Miglior albero, profondità circa 8 | 0,684 | 0,683 | 0,117 | 24,9% |
| Random forest | 0,713 | 0,715 | 0,137 | 28,8% |
| Gradient boosting | 0,713 | 0,717 | 0,138 | 28,1% |

Tolleranze indicate nella guida: ±0,01 per ROC AUC e PR AUC, ±2 punti percentuali per capture e ±1 punto percentuale per what-if. L'albero di profondità 3 può differire maggiormente. La curva di profondità deve mostrare crescita dell'AUC train e peggioramento validation per alberi troppo profondi. La migliore profondità attesa è tra 6 e 10. Nel collaudo KNIME l’overfitting agli alberi profondi è più marcato: a profondità 20 l’AUC train è 0,9679 e quella validation 0,5715, contro 0,876/0,611 nel notebook. Diversi punti profondi della curva superano quindi la tolleranza numerica di ±0,01; il massimo su validation resta a profondità 8. La tabella completa è `depth_curve.csv`.

Lo sweep completo su validation produce:

| Modello / profondità | Alberi | Learning rate | ROC AUC | PR AUC | Capture@10% |
|---|---:|---:|---:|---:|---:|
| Logistica | 0 | 0 | 0.6739 | 0.1095 | 22.83% |
| Boosting, profondità 1 | 1200 | 0.2 | 0.6934 | 0.1230 | 26.07% |
| Boosting, profondità 2 | 1600 | 0.05 | 0.7079 | 0.1314 | 27.11% |
| Boosting, profondità 3 | 800 | 0.05 | 0.7094 | 0.1330 | 27.45% |
| Boosting, profondità 4 | 450 | 0.05 | 0.7088 | 0.1332 | 27.47% |
| Boosting, profondità 6 | 270 | 0.05 | 0.7108 | 0.1345 | 27.45% |
| Boosting, profondità 5 | 300 | 0.05 | 0.7102 | 0.1347 | 27.45% |

Il miglior ROC AUC dello sweep è a profondità 6; il guadagno rispetto a profondità 5 è contenuto. Tutte le configurazioni sono state eseguite, comprese quelle da 1.200 e 1.600 alberi.

La permutation importance eseguita (13 variabili × 5 prove su 50.000 righe) restituisce: tasso **0,1004**, importo **0,0399**, canale **0,0263**, stato **0,0262**, settore **0,0220**, anno **0,0145** di perdita media AUC. Tutte le altre variabili sono sotto 0,01. L’ordine qualitativo del notebook è confermato.

Risultati what-if del collaudo:

| Q | Risultato KNIME |
|---|---|
| Q1 | Franchising 1−0: Startup +0,82, New +0,58, Existing +0,27 punti percentuali; tutti sotto 1 pp |
| Q2 | Garanzia 1−0 negativa per tutti gli otto importi: da −0,85 a −1,63 pp |
| Q3 | Mission 8,32% e Small-loan 8,26% sono i più alti; Express 4,70% il più basso. Delegated 7,70%, Standard 6,47%, Specialty 5,21% |
| Q4 | Senza tasso: AUC test 0,7005, contro 0,7205 del modello completo |
| Q5 | A parità di prestiti: Bank 5,79%, Credit union 5,18%, Non-bank 5,61%; osservati 5,63%, 4,45%, 10,01%. I non-bank inviano il 49,62% dei prestiti tramite Mission |
| Q6b | Con spread calcolato sul solo training: AUC test 0,7223, confrontabile con 0,7205 del modello con tasso |
| Q6a | Dal 4% al 10%: 2010 da 3,06% a 11,14% (+8,08 pp); 2013 +8,23 pp; 2016 +8,93 pp; 2019 da 2,09% a 9,15% (+7,06 pp). La curva 2019 è spostata verso destra |

**Scostamento Q6a:** il valore 2010 al tasso del 10% è 11,14%, contro 9,6% del notebook: supera la tolleranza di 1 pp. Il relativo aumento 4→10 è quindi più marcato. I parametri restano quelli della guida; le curve sono confronti predittivi del modello nativo, non stime causali né curve monotone imposte.

Le conclusioni what-if attese sono: differenze di franchising inferiori a 1 punto percentuale; garanzie associate a rischio inferiore; Mission ancora più rischioso ed Express meno rischioso a parità di prestiti; forte riduzione del divario tra finanziatori; AUC circa 0,698 senza tasso e circa 0,717 sostituendo il tasso con lo spread annuale. Sono confronti predittivi, non stime di effetti causali.

### Matrici di confusione e soglie

Alla soglia 0,5, logistica, albero di profondità 3 e forest non segnalano alcun default. L’albero di profondità 8 intercetta 11 default su 5.519 con 40 falsi allarmi; il boosting non intercetta default e produce 2 falsi allarmi. La buona AUC misura l’ordinamento e non garantisce un buon risultato alla soglia 0,5.

Le soglie del secondo scenario sono 0,11375802010297775 per la forest e 0,11605038425570999 per il boosting, ricavate esclusivamente dalla validation per segnalare circa il 10% dei prestiti. Si classifica positivo con Score ≥ Threshold; eventuali pareggi possono aumentare la quota segnalata. Sul test:

| Modello | TN | FP | FN | TP | Recall | Precisione | Quota segnalata |
|---|---:|---:|---:|---:|---:|---:|---:|
| Forest | 82.545 | 7.728 | 3.869 | 1.650 | 29,90% | 17,59% | 9,79% |
| Boosting | 82.421 | 7.852 | 3.907 | 1.612 | 29,21% | 17,03% | 9,88% |

`classification_thresholds.csv`, `classification_metrics.csv` e `confusion_matrices.csv` riportano soglie, metriche e matrici. Gli otto file `errors_by_...csv` contengono tassi e numerosità per canale, finanziatore, anzianità, settore, stato, anno, tasso e importo; `error_outcome_profiles.csv` descrive TP/TN/FP/FN. I tassi di default mancati sono FN/(TP+FN); i tassi di falsi allarmi sono FP/(FP+TN). I gruppi si sovrappongono. La parte del report `report_04_tree_models.md` ne interpreta i risultati, compresa la differenza tra questa soglia fissata sulla validation e Capture@10% calcolato direttamente sul test.

### Confronto delle soglie alternative

Il ramo 14 riutilizza le previsioni di validation già salvate nei metanodi forest e boosting e le previsioni concatenate del test. Non riaddestra i modelli. Le soglie sono scelte esclusivamente sulla validation, raggruppando i punteggi uguali; la regola di segnalazione è Score ≥ Threshold.

I nuovi file sono `threshold_validation_selection.csv` (8 righe), `threshold_test_comparison.csv` (8 righe) e `threshold_test_confusion_matrices.csv` (16 righe). Le soglie forest sono circa 13,68%, 10,93%, 9,30% e 8,15%: sul test il recall è rispettivamente 20,80%, 32,05%, 41,08% e 48,83%, con 4.338, 8.675, 13.313 e 17.957 falsi allarmi. La soglia 10,93% trova 119 default in più rispetto all’11,38%, aggiungendo 947 falsi allarmi. Le soglie del boosting sono circa 14,21%, 11,09%, 9,31% e 8,07%, con risultati vicini a quelli della forest. Per il confronto si usano i valori non arrotondati dei CSV. Il report interpreta i compromessi e distingue FPR da quota di segnalazioni errate.

## Se un nodo è giallo o rosso

| Nodo / sintomo | Controllo |
|---|---|
| CSV Reader | Percorso e presenza del CSV, intestazioni, separatore virgola, LocationID String, nessun limite di righe |
| Learner con colonne ignorate | Attendi l'esecuzione del CSV e dei partizionatori; verifica che siano disponibili i domini delle colonne String |
| Math Formula | Appendere una nuova colonna; controllare il nome dell'output e i nomi delle colonne aggregate |
| Evaluate / Moving Aggregator | `tp`, prodotto da Sum(y), è Double; `n`, prodotto da Count*(y), è Integer; aggregazione cumulativa attiva |
| Predictor albero / probabilità soltanto 0 e 1 | Append individual class probabilities e Use soft voting entrambi attivi |
| Loop profondità | maxLevels controllato da `depth`; nessun minimo di dimensione figlio nel loop |
| Loop boosting | maxLevels ← depth, nrModels ← models, learningRate ← learning_rate |
| Variable to Table Column | L'input tabellare è la seconda porta esplicita; selezionare depth oppure feature/rep secondo il ramo |
| Target Shuffling | columnName ← feature e seed ← rep; rimescolare soltanto la variabile indicata |
| Random forest senza memoria | Sono già impostati 100 alberi, come consentito dalla guida; sul Mac del collaudo sono stati assegnati 6 GB a KNIME e un thread per lo sweep |
| AUC su validation/test superiore a 0,80 | Verificare subito che Default e DefaultPct non siano entrati tra gli input |
| Salvataggio durante un loop | Attendere il completamento; non chiudere il workflow con nodi ancora in esecuzione |

Il collaudo è stato completato nell’app KNIME 5.12.1. La random forest usa 100 alberi, l’alternativa prevista dalla guida dopo un errore di memoria con 200 alberi. Lo sweep con 1.200/1.600 modelli richiede più memoria dei singoli modelli: nel collaudo sono stati impostati 6 GB (`-Xmx6144m`) e un thread (`-Dorg.knime.core.maxThreads=1`) in `knime.ini`, con riavvio di KNIME.

## Collegamento con gli altri workflow

`01_Data_Cleaning_flow` produce il CSV pulito. I workflow 02, 03 e 04 leggono lo stesso file; non devono essere collegati con frecce né eseguiti tutti in sequenza. Dopo un nuovo cleaning, resetta 04 ed eseguilo nuovamente. Per la condivisione finale esporta il workflow con reset dei risultati, mantenendo il CSV separato nella cartella del workspace.

I notebook, il CSV originale e gli archivi dei workflow 01–03 del repository non sono stati modificati.
