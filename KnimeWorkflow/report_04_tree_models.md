# Workflow 04 — Modelli predittivi del default e interpretazione dei risultati

## Obiettivo dell’analisi

Il workflow `04_Tree_Models_flow` confronta diversi modelli per distinguere i prestiti che presentano un esito di default da quelli che non lo presentano. L’obiettivo è valutare quanto le caratteristiche del finanziamento e dell’impresa permettano di ordinare i prestiti dal meno al più rischioso, e comprendere quali variabili contribuiscano maggiormente alle previsioni.

L’intera analisi è stata realizzata ed eseguita in **KNIME Analytics Platform 5.12.1, usando esclusivamente nodi nativi**. Il notebook iniziale è stato utilizzato come riferimento metodologico; tutti i risultati presentati in questa sezione provengono dall’esecuzione del workflow KNIME.

## Preparazione dei dati e impostazione della valutazione

Il punto di partenza è il dataset pulito prodotto dal workflow 01: **478.956 prestiti**, 17 colonne e nessun valore mancante. I default sono 27.594, pari al **5,76%** dei prestiti. La classe di interesse è quindi poco frequente: un modello che prevedesse sempre l’assenza di default avrebbe circa il 94,24% di risposte corrette, ma non individuerebbe alcun default. Per questo motivo, l’accuratezza complessiva non è stata scelta come criterio principale di confronto.

Nel metanodo di preparazione, `CSV Reader`, `Math Formula`, `Rule Engine` e `Column Filter` sono stati utilizzati per leggere i dati, trasformare l’importo con un logaritmo in base 10 e selezionare le variabili. La trasformazione dell’importo riduce la distanza di scala tra finanziamenti piccoli e grandi. La variabile da prevedere è `Default_cat`, con valore “1” per il default e “0” per gli altri casi.

I modelli utilizzano 13 caratteristiche: importo trasformato, tasso d’interesse iniziale, anno di approvazione, franchising, credito revolving, presenza di garanzie, canale di finanziamento, tipo di finanziatore, tasso fisso o variabile, settore, forma d’impresa, anzianità dell’impresa e stato geografico. Gli identificativi e le copie numeriche dell’esito sono stati esclusi dagli input, evitando che il modello ricevesse direttamente la risposta che deve prevedere. Le variabili categoriche sono gestite dai learner nativi di KNIME.

Due nodi `Table Partitioner` hanno suddiviso i dati in tre gruppi, mantenendo una proporzione di default simile e utilizzando il seme casuale 42:

| Insieme | Prestiti | Funzione |
|---|---:|---|
| Training, circa 60% | 287.373 | Apprendimento dei modelli |
| Validation, circa 20% | 95.791 | Confronto delle configurazioni e scelta della profondità dell’albero |
| Test, circa 20% | 95.792 | Valutazione finale su prestiti esclusi dall’apprendimento |

Questa separazione consente di valutare la capacità di generalizzare a dati non utilizzati per costruire il modello. Il test non è stato usato per scegliere la profondità dell’albero o modificare i parametri in funzione dei risultati finali.

## Modelli realizzati in KNIME

Il workflow è organizzato in metanodi dedicati alla preparazione, all’addestramento, al confronto e all’interpretazione. Sono stati confrontati cinque modelli:

| Modello | Impostazione e ruolo |
|---|---|
| Regressione logistica | Modello di riferimento, per valutare il vantaggio dei metodi ad albero |
| Albero di profondità 3 | Singolo albero con regole semplici e almeno 1.000 prestiti per foglia |
| Albero con profondità selezionata | Confronto di dieci profondità, da 2 a 20, e scelta in base alla validation |
| Random forest | Combinazione di 100 alberi, costruiti con campionamento dei prestiti e delle variabili; almeno 50 prestiti per foglia |
| Gradient boosting | Sequenza di 300 alberi, profondità massima 5 e learning rate 0,05 |

La regressione logistica utilizza i relativi nodi Learner e Predictor. Il singolo albero e la random forest utilizzano `Tree Ensemble Learner/Predictor`, configurando un solo albero nel primo caso. Il boosting utilizza `Gradient Boosted Trees Learner/Predictor`. I confronti tra configurazioni sono automatizzati tramite loop e variabili di flusso. La random forest è stata impostata a 100 alberi per consentirne l’esecuzione con la memoria disponibile.

Un componente nativo riutilizzabile, `Evaluate`, calcola le stesse metriche per tutti i modelli. Il confronto finale comprende una tabella riepilogativa, le curve ROC e grafici delle prestazioni. Tutti i rami del workflow sono stati eseguiti, producendo 48 tabelle di risultati, comprese quelle del ramo aggiuntivo dedicato alle matrici di confusione e agli errori.

## Come leggere le metriche

Sono state utilizzate tre misure complementari:

- **ROC AUC:** misura la capacità di assegnare un rischio maggiore ai prestiti in default rispetto agli altri. Un valore di 0,5 corrisponde a un ordinamento casuale; 1 indica una separazione perfetta. Un’AUC di 0,72 non significa che il 72% dei prestiti sia classificato correttamente.
- **Average precision, indicata come PR AUC nelle tabelle:** riassume il rapporto tra precisione e capacità di recuperare i default al variare della soglia. È utile con una classe positiva poco frequente. Il riferimento di un ordinamento casuale è approssimativamente la frequenza dei default, in questo caso 0,0576.
- **Capture@10%:** percentuale di tutti i default contenuta nel 10% dei prestiti con il rischio previsto più alto. Una selezione casuale ne conterrebbe, in media, circa il 10%.

Queste misure valutano soprattutto l’ordinamento dei prestiti. Non dimostrano che le probabilità prodotte siano perfettamente calibrate, cioè coincidenti con le frequenze di default effettive.

## Risultati sul test

| Modello | ROC AUC | PR AUC | Default intercettati nel 10% a rischio più alto |
|---|---:|---:|---:|
| Regressione logistica | 0,6882 | 0,1185 | 24,59% |
| Albero di profondità 3 | 0,6515 | 0,0922 | 19,25% |
| Albero selezionato, profondità 8 | 0,6849 | 0,1217 | 25,76% |
| Random forest | **0,7237** | **0,1510** | **30,31%** |
| Gradient boosting | 0,7205 | 0,1456 | 29,44% |

La **random forest ottiene i valori migliori nelle tre metriche**, seguita da vicino dal gradient boosting. Considerando soltanto il 10% dei prestiti a rischio più alto secondo la forest, si concentra il 30,31% dei default: circa tre volte la quota attesa selezionando casualmente la stessa quantità di prestiti. Il risultato è migliore della regressione logistica, che intercetta il 24,59%, e dell’albero semplice, che intercetta il 19,25%.

Il miglioramento dei modelli che combinano molti alberi suggerisce l’utilità di rappresentare relazioni non lineari e combinazioni tra le caratteristiche. L’albero di profondità 3 offre regole più facilmente leggibili, ma perde capacità predittiva. L’albero di profondità 8 recupera parte di questa capacità, raggiungendo prestazioni vicine alla logistica.

La differenza di ROC AUC tra forest e boosting è piccola, circa 0,0032. In assenza di intervalli di confidenza o valutazioni ripetute, il risultato consente di descrivere la forest come migliore in questo test, senza affermare una superiorità generale certa. Nel complesso, AUC intorno a 0,72 indicano una capacità discriminante moderata: una parte consistente dei default resta fuori dal gruppo del 10% a rischio più alto.

## Matrici di confusione: quali previsioni sbagliamo

Le metriche precedenti valutano la capacità di ordinare i prestiti per rischio. Per capire gli errori di classificazione, abbiamo aggiunto in KNIME il metanodo `13_Confusion_and_errors`, che riutilizza le previsioni del test senza riaddestrare i cinque modelli. Attraverso `Rule Engine`, `Math Formula` e `GroupBy`, ogni prestito viene assegnato a uno dei quattro casi:

- **Vero positivo (TP):** il modello segnala un default che si è effettivamente verificato.
- **Falso negativo (FN):** il modello non segnala un prestito che è poi risultato in default: è un default mancato.
- **Falso positivo (FP):** il modello segnala un prestito che non risulta in default: è un falso allarme.
- **Vero negativo (TN):** il modello non segnala un prestito che non risulta in default.

### La soglia del 50% non intercetta i default

La matrice dipende dalla soglia con cui trasformiamo il rischio previsto in una classe. Abbiamo inizialmente classificato come positivo un prestito con probabilità prevista almeno pari al 50%.

| Modello, soglia 50% | Default individuati, TP | Default mancati, FN | Falsi allarmi, FP | Non-default corretti, TN |
|---|---:|---:|---:|---:|
| Regressione logistica | 0 | 5.519 | 0 | 90.273 |
| Albero profondità 3 | 0 | 5.519 | 0 | 90.273 |
| Albero profondità 8 | 11 | 5.508 | 40 | 90.233 |
| Random forest | 0 | 5.519 | 0 | 90.273 |
| Gradient boosting | 0 | 5.519 | 2 | 90.271 |

**Con questa soglia, anche i modelli migliori per AUC non individuano quasi nessun default.** La random forest classifica tutti i prestiti come negativi: ottiene un’accuratezza del 94,24%, ma perde tutti i 5.519 default. Non c’è contraddizione con l’AUC di 0,7237: il modello può ordinare utilmente i prestiti pur assegnando a tutti un rischio inferiore al 50%. Questo risultato mostra perché l’accuratezza e l’uso automatico della soglia 0,5 sarebbero fuorvianti per il nostro obiettivo.

### Un secondo scenario: segnalare circa il 10% dei prestiti

Per forest e boosting abbiamo considerato uno scenario coerente con il precedente Capture@10%: fissare la soglia per segnalare circa il 10% dei prestiti. La soglia è stata ricavata **esclusivamente dalla validation**, prendendo il punteggio al confine del suo 10% a rischio più alto, e poi applicata al test senza modificarla. È circa **11,38% per la forest** e **11,61% per il boosting**; nel workflow si utilizzano i valori completi, senza arrotondamento.

Queste soglie descrivono un budget di segnalazioni e non sono state ottimizzate rispetto a costi o benefici economici. Le quote effettivamente segnalate nel test sono 9,79% e 9,88%, poiché la soglia è fissata su un insieme diverso.

La matrice della random forest sul test diventa:

| Esito effettivo | Predetto negativo: non segnalato | Predetto positivo: segnalato | Totale |
|---|---:|---:|---:|
| Nessun default | **82.545 TN** | **7.728 FP** | 90.273 |
| Default | **3.869 FN** | **1.650 TP** | 5.519 |
| Totale | 86.414 | 9.378 | 95.792 |

La forest individua quindi **il 29,90% dei default**, lasciandone fuori il **70,10%**. Tra i 9.378 prestiti segnalati, il **17,59%** è effettivamente in default; l’82,41% costituisce un falso allarme. Rispetto a tutti i 90.273 prestiti senza default, i falsi positivi sono invece l’**8,56%**. Sono due percentuali diverse, perché hanno denominatori diversi.

| Modello, soglia da validation | TP | FN | FP | TN | Default individuati | Default tra i segnalati |
|---|---:|---:|---:|---:|---:|---:|
| Random forest | 1.650 | 3.869 | 7.728 | 82.545 | 29,90% | 17,59% |
| Gradient boosting | 1.612 | 3.907 | 7.852 | 82.421 | 29,21% | 17,03% |

La forest mantiene un piccolo vantaggio anche in questo scenario. Tuttavia, entrambi i modelli perdono circa sette default su dieci e producono numerosi falsi allarmi. La loro utilità nel concentrare il rischio non equivale quindi a una classificazione individuale affidabile di tutti i prestiti.

Il 29,90% della forest differisce dal Capture@10% del 30,31% riportato prima: Capture@10% prende esattamente il 10% più rischioso del test, mentre qui applichiamo una soglia stabilita sulla validation, che nel test ne seleziona il 9,79%. Non abbiamo modificato la soglia per migliorare il risultato del test.

### Quali default restano fuori dalle segnalazioni

Abbiamo calcolato gli errori per importo, tasso, canale, finanziatore, anzianità dell’impresa, settore, stato e anno. Per confrontare i gruppi, la quota di default mancati è calcolata come **FN / (TP + FN)** all’interno di ciascun gruppo. Le evidenze seguenti riguardano la forest con soglia da validation; i gruppi si sovrappongono e non devono essere sommati.

| Gruppo | Default effettivi nel gruppo | Default mancati | Quota mancata |
|---|---:|---:|---:|
| Importo oltre 500.000 dollari | 442 | 442 | 100,00% |
| Tasso inferiore al 5% | 190 | 188 | 98,95% |
| Tasso tra 5% incluso e 6% escluso | 781 | 763 | 97,70% |
| Canale Standard | 363 | 347 | 95,59% |
| Credit union | 150 | 141 | 94,00% |

Il modello fatica quindi a far entrare nelle segnalazioni i default appartenenti a profili cui assegna generalmente punteggi contenuti, come prestiti grandi o con tassi bassi. Per esempio, sopra 500.000 dollari non intercetta nessuno dei 442 default del test: questo non significa che sbagli tutti i prestiti di quella fascia, che comprende 18.679 osservazioni, ma che non ne recupera gli esiti positivi con la soglia scelta.

È utile distinguere questa difficoltà dal numero assoluto di errori. Il canale Express raccoglie **2.094 falsi negativi**, più di ogni altro canale, e contiene anche il maggior numero di default, 2.736. La sua quota mancata è il 76,54%, inferiore al 95,59% di Standard. Analogamente, le imprese già esistenti concentrano 2.352 default mancati su 3.283: l’elevato numero di errori riflette anche la numerosità del gruppo.

Il boosting mostra limiti simili: non intercetta 434 dei 442 default sopra 500.000 dollari e perde il 96,80% dei default nella fascia di tasso 5–6%. Il fenomeno emerge quindi in entrambi i modelli.

### Dove si concentrano i falsi allarmi

Per i falsi positivi il denominatore corretto è il numero di prestiti **senza default** del gruppo: **FP / (FP + TN)**. Nella forest:

| Gruppo | Prestiti senza default | Falsi allarmi | Quota di falsi allarmi tra i non-default |
|---|---:|---:|---:|
| Canale Mission | 3.021 | 1.326 | 43,89% |
| Finanziatori non-bank | 3.334 | 1.048 | 31,43% |
| Tasso almeno pari all’8% | 14.985 | 4.064 | 27,12% |
| Importo fino a 50.000 dollari incluso | 29.800 | 4.213 | 14,14% |

Le segnalazioni privilegiano profili che il modello considera più rischiosi, ma numerosi prestiti con tali caratteristiche non presentano default. I falsi positivi della forest hanno un tasso d’interesse medio dell’8,28%, molto vicino all’8,30% dei veri positivi. Il solo tasso elevato, pur essendo informativo per il rischio, non permette dunque di distinguere tutti i default dai prestiti regolari.

Questi confronti sono descrittivi del test e della soglia adottata. Le caratteristiche dei gruppi sono correlate, quindi non possiamo attribuire gli errori a una singola variabile né usare queste percentuali come effetti indipendenti. Inoltre, un falso allarme rispetto alla classe binaria non dimostra da solo che la probabilità stimata fosse errata: un rischio previsto del 15% resta compatibile con molti prestiti senza default.

L’analisi degli errori precisa la conclusione del confronto: **forest e boosting sono utili per ordinare il rischio, ma la soglia standard non intercetta i default e una soglia più bassa comporta molti falsi allarmi**. Per un eventuale uso operativo servirebbero una valutazione esplicita dei costi di FP e FN, della calibrazione e della stabilità dei risultati su nuovi periodi. Le matrici sono disponibili nel workflow, insieme alle tabelle dei singoli errori e dei profili per gruppo.


## Confronto di soglie alternative: più default individuati e più falsi allarmi

Per valutare quanto possiamo aumentare il recupero dei default, abbiamo aggiunto il metanodo nativo `14_Threshold_comparison`. Il confronto riguarda random forest e gradient boosting, riutilizzando le previsioni già salvate. I modelli non sono stati riaddestrati: cambia soltanto la soglia oltre la quale un prestito viene segnalato.

### Come abbiamo scelto le alternative

Nella validation abbiamo valutato ogni soglia corrispondente a un punteggio distinto, raggruppando i punteggi uguali e calcolando progressivamente veri e falsi positivi. Abbiamo poi considerato quattro limiti al **tasso di falsi positivi, FPR**: 5%, 10%, 15% e 20%. Per ogni limite, KNIME ha scelto la soglia che individua più default senza superarlo sulla validation. A parità di default individuati, è stata preferita la soluzione con meno falsi positivi.

Un limite FPR del 10% significa segnalare per errore al massimo il 10% dei prestiti **senza default** nella validation. Non significa che soltanto il 10% delle segnalazioni sia sbagliato, né che venga segnalato il 10% di tutti i prestiti. La quota di default tra le segnalazioni è invece misurata dalla precisione.

Le otto soglie così selezionate, quattro per modello, sono state applicate al test senza modificarle. I limiti sono criteri di selezione sulla validation: il loro rispetto su dati nuovi non è garantito. Le soglie riportate sotto sono arrotondate per leggibilità; KNIME utilizza i valori completi.

### Random forest: risultati sul test

Il test contiene 5.519 default e 90.273 prestiti senza default. Il riferimento precedente, con soglia 11,38%, è incluso per rendere immediato il confronto.

| Scenario scelto sulla validation | Soglia di rischio | Default trovati (numero e quota) | Falsi allarmi | FPR sul test | Default tra i segnalati |
|---|---:|---:|---:|---:|---:|
| Limite FPR 5% | 13,68% | 1.148 (20,80%) | 4.338 | 4,81% | 20,93% |
| Riferimento: 10% dei prestiti segnalati | 11,38% | 1.650 (29,90%) | 7.728 | 8,56% | 17,59% |
| Limite FPR 10% | 10,93% | 1.769 (32,05%) | 8.675 | 9,61% | 16,94% |
| Limite FPR 15% | 9,30% | 2.267 (41,08%) | 13.313 | 14,75% | 14,55% |
| Limite FPR 20% | 8,15% | 2.695 (48,83%) | 17.957 | 19,89% | 13,05% |

I risultati mostrano quattro possibili compromessi rispetto al riferimento precedente:

- **Ridurre i falsi allarmi:** con soglia 13,68% si eliminano 3.390 falsi allarmi, ma si perdono anche 502 default prima individuati. La quota di default intercettati scende dal 29,90% al 20,80%.
- **Aumentare moderatamente il recupero:** con soglia 10,93% si individuano 119 default aggiuntivi, con 947 falsi allarmi aggiuntivi: circa **8 falsi allarmi in più per ogni default aggiuntivo trovato**. Il recupero sale al 32,05%, mentre l’FPR passa dall’8,56% al 9,61%.
- **Superare il 40% dei default individuati:** con soglia 9,30% si raggiunge il 41,08%. Rispetto al riferimento, si trovano 617 default aggiuntivi con 5.585 falsi allarmi aggiuntivi. I prestiti segnalati diventano il 16,26% del test e il 14,55% delle segnalazioni corrisponde a default.
- **Avvicinarsi alla metà dei default:** con soglia 8,15% si raggiunge il 48,83%, ma i falsi allarmi sono 17.957. Il modello segnala il 21,56% di tutti i prestiti e solo il 13,05% delle segnalazioni corrisponde a default.

La soglia 10,93% è quindi un’alternativa vicina alla soluzione iniziale, se consideriamo accettabile un FPR intorno al 10%. Il miglioramento del recupero è però contenuto. Aumentarlo fino al 40–49% richiede un incremento molto più consistente delle segnalazioni errate. Questi scenari descrivono conseguenze diverse, senza stabilire una soglia universalmente migliore.

### Gradient boosting: confronto con la forest

| Scenario scelto sulla validation | Soglia di rischio | Default trovati (numero e quota) | Falsi allarmi | FPR sul test | Default tra i segnalati |
|---|---:|---:|---:|---:|---:|
| Limite FPR 5% | 14,21% | 1.116 (20,22%) | 4.380 | 4,85% | 20,31% |
| Limite FPR 10% | 11,09% | 1.728 (31,31%) | 8.841 | 9,79% | 16,35% |
| Limite FPR 15% | 9,31% | 2.244 (40,66%) | 13.484 | 14,94% | 14,27% |
| Limite FPR 20% | 8,07% | 2.677 (48,51%) | 17.928 | 19,86% | 12,99% |

Il boosting presenta un andamento simile. La forest trova leggermente più default e produce meno falsi allarmi nei primi tre scenari. Nel quarto le prestazioni sono molto vicine: la forest trova 18 default in più, con 29 falsi allarmi in più. Il confronto non evidenzia quindi un vantaggio sostanziale del boosting nella gestione delle soglie.

### Cosa possiamo concludere dalla scelta della soglia

**Possiamo intercettare più default, ma il miglioramento richiede di accettare più falsi positivi.** Per questi modelli, trovare circa un terzo dei default comporta falsi allarmi su circa il 10% dei prestiti regolari; arrivare vicino alla metà comporta falsi allarmi su circa il 20%. Abbassare la soglia cambia il compromesso tra gli errori, mentre la capacità del modello di ordinare il rischio resta la stessa.

La scelta finale dipenderebbe dal costo di perdere un default e dal costo di una segnalazione errata. Il progetto non assegna valori economici a questi errori: presentiamo pertanto scenari confrontabili, senza indicarne uno come economicamente ottimale.

Il confronto è un approfondimento esplorativo svolto dopo la prima analisi sullo stesso test. La selezione delle soglie utilizza soltanto la validation, ma questa estensione non costituisce una nuova verifica indipendente su altri dati. Inoltre, i profili degli errori descritti nella sezione precedente restano riferiti alla soglia iniziale dell’11,38% della forest e dell’11,61% del boosting: cambiando soglia cambiano anche i prestiti che rientrano fra FP e FN.


## Complessità dei modelli e rischio di overfitting

Per il singolo albero, il loop sulle profondità ha selezionato **8**, con ROC AUC di validation pari a 0,6733. Aumentando ulteriormente la profondità, il modello migliora sui dati di training ma peggiora sui dati di validation. A profondità 20, l’AUC raggiunge 0,9679 sul training e scende a 0,5715 sulla validation. Questo divario è un esempio di *overfitting*: l’albero apprende dettagli specifici dei dati usati per addestrarlo, con una minore capacità di generalizzare.

Il confronto tra configurazioni del boosting mostra invece un guadagno rilevante passando dalla logistica agli alberi di profondità 1 e 2: l’AUC di validation passa rispettivamente da 0,6739 a 0,6934 e 0,7079. Per le configurazioni più complesse rimane intorno a 0,709–0,711. I benefici aggiuntivi sono quindi contenuti. Il confronto riguarda configurazioni che differiscono anche per numero di alberi e, nel primo caso, learning rate; non misura il solo effetto della profondità.

## Quali variabili contribuiscono alle previsioni

La *permutation importance* è stata calcolata sul modello di boosting utilizzando un campione di 50.000 prestiti del test. Una variabile alla volta viene rimescolata tra i prestiti, interrompendo il suo legame con l’esito; si misura quindi quanto diminuisce l’AUC. L’operazione è ripetuta cinque volte per ciascuna delle 13 variabili.

| Variabile | Diminuzione media dell’AUC |
|---|---:|
| Tasso d’interesse iniziale | 0,1004 |
| Importo trasformato | 0,0399 |
| Canale di finanziamento | 0,0263 |
| Stato geografico | 0,0262 |
| Settore | 0,0220 |
| Anno di approvazione | 0,0145 |

Le altre variabili producono diminuzioni inferiori a 0,01. **Il tasso d’interesse è la variabile da cui dipendono maggiormente le previsioni del boosting.** La sua importanza può riflettere informazioni sul rischio già incorporate nelle condizioni del finanziamento. Il risultato non dimostra che un aumento del tasso provochi il default. Inoltre, variabili correlate possono condividere informazioni: un’importanza bassa non equivale necessariamente all’assenza di una relazione con l’esito.

## Simulazioni: come cambiano le previsioni al variare delle caratteristiche

I rami what-if utilizzano il boosting per confrontare scenari sul medesimo campione di 50.000 prestiti. Con `Cross Joiner` si costruiscono copie dei prestiti assegnando valori alternativi ad alcune caratteristiche; `Predictor` e `GroupBy` calcolano poi il rischio medio previsto. In questo modo si confrontano gli scenari mantenendo uguale la distribuzione delle altre caratteristiche nel campione.

| Analisi | Risultato KNIME e interpretazione |
|---|---|
| Franchising | La differenza prevista tra franchising e non franchising è di +0,82 punti percentuali per le startup, +0,58 per le imprese nuove e +0,27 per quelle esistenti. Nel modello, l’associazione con il franchising è quindi contenuta. |
| Garanzie | Negli otto importi analizzati, la presenza di garanzie è associata a un rischio previsto più basso, con differenze da −0,85 a −1,63 punti percentuali. |
| Canali | Applicando ciascun canale allo stesso campione, Mission e Small-loan hanno i valori più alti, circa 8,32% e 8,26%; Express il più basso, 4,70%. Le differenze tra canali restano anche dopo questo confronto. |
| Tipo di finanziatore | I tassi osservati sono circa 5,63% per le banche, 4,45% per le credit union e 10,01% per i non-bank. Negli scenari sullo stesso campione diventano 5,79%, 5,18% e 5,61%: il divario si riduce molto. Ciò è coerente con un ruolo rilevante della diversa composizione dei prestiti; il 49,62% dei prestiti dei non-bank passa dal canale Mission. |
| Tasso e anno | Passando dal 4% al 10%, il rischio medio previsto aumenta dal 3,06% all’11,14% nello scenario 2010 e dal 2,09% al 9,15% nello scenario 2019. La relazione prevista tra tasso e rischio cambia quindi anche in funzione dell’anno. |

Sono stati inoltre addestrati due modelli alternativi. Rimuovendo il tasso d’interesse, l’AUC test scende da **0,7205 a 0,7005**, confermando il suo contributo informativo. Sostituendolo con lo *spread*, definito come differenza tra il tasso del prestito e il tasso mediano del suo anno, l’AUC è **0,7223**. Le mediane annuali sono state calcolate esclusivamente sul training e poi applicate al test. Il risultato suggerisce che anche la posizione del tasso rispetto al contesto annuale conserva informazioni utili.

Le simulazioni descrivono il comportamento del modello: **non stimano l’effetto causale di cambiare tasso, garanzia o canale su un prestito reale**. Alcune combinazioni costruite artificialmente possono essere poco rappresentate nei dati. Le differenze vanno quindi interpretate come associazioni predittive, con questa limitazione.

## Conclusioni e limiti

Il workflow KNIME mostra che la combinazione di più alberi migliora l’ordinamento dei prestiti per rischio rispetto a un singolo albero. La random forest raggiunge i migliori risultati nel test, mentre il boosting offre prestazioni molto vicine e permette di approfondire il ruolo delle variabili e gli scenari what-if. Il tasso d’interesse, l’importo e il canale di finanziamento risultano particolarmente informativi.

La valutazione si basa su una singola suddivisione casuale e stratificata. Il test contiene quindi prestiti dello stesso contesto generale del training e non verifica specificamente la capacità di prevedere anni futuri. Sono state confrontate la soglia standard, le soglie definite sulla validation per un budget di segnalazioni del 10% e otto alternative selezionate con limiti al tasso di falsi positivi del 5%, 10%, 15% e 20%. Non sono stati valutati la calibrazione delle probabilità o il costo dei diversi errori, né è stata selezionata una soglia ottimale per un impiego operativo. I risultati supportano il confronto tra modelli all’interno del progetto; non costituiscono da soli una validazione per decisioni automatiche di credito.

Il notebook ha fornito il riferimento per le analisi. Le implementazioni native di KNIME e l’assegnazione dei prestiti ai tre insiemi producono differenze numeriche, soprattutto per gli alberi profondi e alcuni scenari. Le conclusioni del report si basano sui risultati effettivamente ottenuti in KNIME, senza richiedere l’esecuzione del notebook o di codice esterno.
