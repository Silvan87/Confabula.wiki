## Requisiti

Gli autori di avventure testuali che intendono utilizzare Confabula è sufficiente che imparino i comandi descritti in questa guida. Non è necessario conoscere JavaScript e, per quanto possa tornare utile, nemmeno HTML e CSS sono requisiti necessari. Attualmente non esiste un editor grafico per scrivere le storie interattive e quindi occorre lavorare con un editor di testo che colori il codice. Potete usare il vostro editor preferito o in alternativa utilizzare [Notepad2-mod](http://xhmikosr.io/notepad2-mod/): con le impostazioni e i colori personalizzati salvati nel file '[notepad2.ini](https://github.com/Druido87/Confabula/blob/master/strumenti/Notepad2.ini)'.

## Come iniziare

Il primo passo è scaricare il codice sorgente dell'ultima versione rilasciata. Nel caso di applicazioni JavaScript il codice sorgente è al tempo stesso l'applicazione eseguibile. Per creare e distribuire la vostra avventura testuale dovete copiare la cartella 'sorgente' dove preferite, rinominare questa cartella dandogli il nome della vostra storia (es. "La grande avventura") e dentro troverete 4 file:

- INIZIA.html vi serve solo per fare 2 click ed avviare la storia nel browser (è necessario usare Firefox o Chrome od Opera, perché Explorer e Safari non supportano una caratteristica che si è deciso di utilizzare, ma entro un tempo ragionevole è facile che il supporto sarà completo ovunque).

- interprete.js serve per far funzionare la storia ed è sufficiente che sia presente: non vi servirà mai modificarlo o capirlo ed è anche il file più complesso di Confabula, nonché il suo "cervello".

- stile.css non è obbligatorio modificarlo, ma quasi chiunque vorrà personalizzare i colori e il carattere del testo. Aprendolo potete vedere che ci sono due parti: la prima in alto è quella da personalizzare, mentre la seconda in basso che inizia con "Impostazioni raccomandate" è quella che potete ignorare.

- scene.js accoglierà il lavoro principale (pressocché totale) dell'autore di una nuova storia interattiva e per scriverci dentro correttamente occorre imparare ad usare una serie di istruzioni e comprendere alcuni aspetti della logica dell'applicazione. L'apprendimento non è banale, ma non è nemmeno complicato, e si intende fornirlo tramite questa guida.

## Personalizzare lo stile

Dentro il file 'stile.css', nella parte iniziale prima indicata che interessa all'autore, per ogni parametro da impostare c'è un breve commento che vi spiega quale aspetto modificherete. I colori sono definiti con 6 caratteri esadecimali preceduti da cancelletto (es. #000000). I primi due riguardano il colore rosso (R), i secondi due il colore verde (G) e gli ultimi due il colore blu (B). Per approfondire i colori esadecimali RGB potete leggere qui: http://riemann.unica.it/studenti/guida/colori.html - Talvolta i colori sono definiti con 3 caratteri ed è sottintesa la loro duplicazione, quindi è come se fossero 6 caratteri, per esempio, #c70 corrisponde a #cc7700. La dimensione del carattere e della larghezza della storia è espressa in pixel e sarà sufficiente modificare il numero che troverete.

Se avete una conoscenza approfondita di CSS3 potrete impostare @font-face (fondamentale nel caso in cui non userete un carattere standard) e fare altri interventi più profondi e raffinati.

## Scrivere l'avventura testuale

### La logica fondamentale dell'applicazione

Detto quanto basta sullo stile, tutto il lavoro viene svolto su 'scene.js'. Prima di arrivare alle istruzioni che definiscono le scene, bisogna comprendere la logica fondamentale dell'applicazione. 'scene.js' è composto da 3 parti presentate con tre commenti: // Istruzioni sui vocaboli della storia interattiva ; // Istruzioni generali che valgono in tutte le scene ; // Istruzioni specifiche per ciascuna scena .

### Istruzioni sui vocaboli della storia interattiva

La prima parte (vocabolario) tramite Lingua.predicati vi consente di definire quali predicati saranno disponibili nella vostra storia. In realtà, è una funzione puramente informativa, potreste anche lasciare Lingua.predicati vuoto ( Lingua.predicati = []; ). Però occorrerà poi prevedere numerosissimi input testuali del giocatore e avvalersi di ricchi sinonimi, altrimenti l'utente potrebbe non indovinare mai la frase (con il relativo predicato iniziale) che avete scelto per far accadere una determinata cosa. L'elenco dei predicati, visualizzabili nel gioco scrivendo 'vocabolario', aiuta a capire che cosa è lecito fare, senza perdersi in numerosi tentativi, ma al tempo stesso guida verso la soluzione, perché il giocatore può iniziare a provare tutte le possibili combinazioni. Se Confabula riuscirà ad implementare una gestione della lingua molto avanzata, magari sarà possibile fare a meno dell'ausilio dei predicati disponibili. In ogni caso, resterà una scelta dell'autore se offrire un vocabolario o meno.

Passando a Lingua.equivalenze, qui potrete stabilire quali parole sono sinonime (es. "ciotola" e "scodella"), quali parole sono comunque equivalenti, cioè è indifferente se venga usata una parola o l'altra (es. "chiave" e "chiavi" oppure "nord" ed "n"), ed anche consentire di usare predicati in prima persona o nella forma dell'imperativo (es. "prendo" e "prendi"). Attualmente c'è il limite che solo una parola può essere equivalente ad un'altra parola e non funzionano ancora gruppi di parole (es. "esamino" e "vado ad esaminare"), ma si intende superare questo limite nelle prossime versioni.

Sia per Lingua.predicati che per Lingua.equivalenze è importante rispettare la sintassi che già trovate. Le parole vanno messe dentro le doppie virgolette (funziona anche l'apice, ma è strettamente consigliato usare sempre le virgolette per evitare problemi quando poi compare un apostrofo). Le parole vanno separate con una virgola. Dentro Lingua.predicati c'è una lista dentro parentesi quadrate e potete allungarla rispettando la sintassi che trovate, per aggiungere nuovi predicati disponibili. Dentro Lingua.equivalenze c'è una lista di liste, sempre racchiuse da parentesi quadrate e sempre separate da una virgola. Le liste interne (ovviamente più brevi di quella lunga che include tutto) servono per definire quali parole sono equivalenti ad altre parole. Per esempio ["", "il", "lo", "la", "i", "gli", "le", "l", "gl"] dice che è indifferente usare un qualsiasi articolo determinativo e, siccome la prima parola è vuota (virgolette che non racchiudono niente), significa che l'articolo può essere persino sottointeso. Però, è una possibilità pericolosa e si consiglia di non utilizzarla mai, tranne quelle che già trovate impostate. L'unico predicato che si può sottointendere è ["", "esamino", "esamina"] dato che è utilizzato molto frequentemente. Inoltre, si può vedere che usare "esamino" in prima persona sarà equivalente ad usare l'imperativo "esamina".

### Istruzioni generali che valgono in tutte le scene

Dentro la sezione delle istruzioni generali, potete definire gli aspetti e i comandi che valgono in tutte le scene. Vediamo subito il primo e più semplice esempio: titolo("La mia storia"); Tutte le istruzioni hanno un nome, poi si aprono le parentesi e dentro si inseriscono i dettagli dell'istruzione separandoli con una virgola (se sono più di uno), alla fine è necessario terminare la riga con un punto e virgola che significa "fine istruzione". Finché non esisterà un editor visuale sarà necessario prestare attenzione alla sintassi e non sbagliarla, altrimenti la storia non funzionerà. L'istruzione titolo è intuitiva, scrivendo il titolo che avete scelto per la vostra storia, questo comparirà nella scheda del browser in cui avrete aperto la storia.

Ci sono altre istruzioni che troverete già impostate, ma prima di analizzarle, è necessario comprendere che l'ordine in cui vengono inserite è importante. Queste istruzioni non sono eseguite subito, ma vengono continuamente monitorate e quando si verificano le giuste condizioni che le soddisfano, allora le istruzioni fanno scattare delle azioni. Vedremo meglio le implicazioni dell'ordine delle istruzioni in seguito.

### Istruzioni specifiche per ciascuna scena

Dentro la sezione delle istruzioni specifiche per ciascuna scena, vedrete che queste ultime sono distinte da "case 1:", "case 2:", "case 3:", ecc. Il numero corrisponde all'ID (numero identificativo) della scena da definire. Dopo la dichiarazione di una scena "case 1:" e dopo aver inserito tutte le vostre righe di istruzioni, dovete sempre concludere con "break;" altrimenti accadranno comportamenti imprevisti nella storia. Non dimenticatelo! Altri dettagli come Scena.avvia e Scena.concludi li potete tranquillamente ignorare e lasciare così come li trovate.

Ogni volta che, nel gioco, passate da una scena ad un'altra, tutte le istruzioni definite nella scena lasciata smettereanno di valere. Quel che modificate a livello di oggetti (es. la chiave, il bastone, ecc.) e variabili (es. "statua scoperta", "fabbrica esplosa", ecc.) continueranno a valere lungo tutta la storia. Inoltre, le istruzioni di una scena hanno la priorità sulle istruzioni generali. Per esempio, rispondi("aiuto", "Ora non ti posso aiutare."); eventualmente presente nelle istruzioni generali comporta che se il giocatore scrive "aiuto" riceve la risposta "Ora non ti posso aiutare.". Se nella scena 2 mettiamo l'istruzione rispondi("aiuto", "Controlla bene tutti i mobili."); quando nella scena 2 scriveremo "aiuto" non otterremo la risposta generale "Ora non ti posso aiutare.", ma la risposta specifica "Controlla bene tutti i mobili.". Quindi le istruzioni di scena hanno la priorità sulle istruzioni generali. Infine, le istruzioni di scena, così come quelle generali, hanno un ordine che dà la priorità alla prima istruzione che si incontra rispetto alle successive ed occorre acquisire dimestichezza con queste logiche.

### Elenco delle istruzioni disponibili

##### titolo("La grande avventura");

Imposta il titolo della storia che comparirà nella scheda del browser su cui la storia è stata aperta.

Siccome le istruzioni contengono spesso degli argomenti testuali dentro doppie virgolette, la doppia virgoletta se usata dentro i testi interromperà il testo. Potete evitare di usarla oppure la dovete far precedere da un carattere speciale: la barra \ . Esempio: "Voglio usare queste \" che sono le virgolette", così non comparirà la barra, ma solo le virgolette, senza che il testo sia spezzato. Questo vale per tutte le istruzioni a seguire.

##### coloreSfondo("#400");

I comandi dedicati ai colori o allo stile in generale non si usano mai nelle istruzioni generali. Lo stile predefinito si modifica sul file 'stile.css'. Quindi, questo e i seguenti comandi sullo stile si usano nelle scene specifiche e sovrascrivono temporaneamente lo stile predefinito. Passando alla prossima scena si ripresenterà lo stile predefinito. Il 'coloreSfondo' imposta il colore dello sfondo con la notazione esadecimale prima spiegata.

##### coloreTesto("#fff", "#808080");

Il 'coloreTesto' può limitarsi a passare il primo colore oppure passare due colori. Il primo è il colore del testo ordinario, mentre il secondo è il colore del testo inviato dal giocatore di cui rimane traccia per capire cosa è stato detto.

##### coloreScelte("#cc0", "#ff0");

Il 'coloreScelte' può inviare anch'esso un solo colore, ma di norma si specificano tutti e due. Il primo colore riguarda il colore delle scelte selezionabili (i punti cardinali sono considerati scelte selezionabili), il secondo colore riguarda la scelta su cui si passa sopra con il puntatore, quindi la scelta selezionata. 

##### coloreErrore("#f00");

Il 'coloreErrore' riguarda il colore della scritta che compare "Prova qualcos'altro...", quando l'input inserito dal giocatore non corrisponde a nulla di valido.

##### carattereTesto("Arial", 18, "giustificato");

Il 'carattereTesto' imposta in prima posizione il tipo di font o carattere del testo; in seconda posizione, specificando solo un numero senza virgolette, la grandezza in pixel del carattere usato; la terza posizione serve per specificare l'allineamento ed è valido: "giustificato", "centrato", "destra", "sinistra".

##### testo("Sei in giardino ed è notte.&lt;br /&gt;Puoi vedere: la luna.");

Il comando testo è vietato nelle istruzioni generali. Serve per far comparire il testo della scena in cui il giocatore giunge. È possibile usare il comando più volte per creare più paragrafi. Se volete andare a capo in modo semplice potete usare il tag html &lt;br /&gt; (break). Quando si descrive una scena, si possono nominare molti oggetti, ma è difficile creare una vera interazione con tutti quelli nominati. Quindi si usa specificare ciò che uno "può vedere" nel senso che ci può interagire. Questa è una scelta dell'autore, si potrebbe anche evitare la tecnica del "Puoi vedere", ma attenzione alla giocabilità.

Quasi tutti i comandi, consentono di inserire, separati da virgole, più dettagli. Per esempio, per il comando 'testo' esiste la possibilità di scrivere: testo("Benvenuto nel castello misterioso!", "centrato"); Come potete vedere, in seconda posizione (dopo la virgola) è stato aggiunto un altro dettaglio ed occorre imparare il significato di questi dettagli aggiuntivi. In questo caso, si poteva scrivere "giustificato" o "centrato" o "destra" o "sinistra" per dare l'allineamento desiderato al testo.

Infine, per chi conosce HTML, considerate che quasi sempre potete usare HTML, quindi mettere in grassetto delle parole, dargli un colore personalizzate o altri effetti più sofisticati se usate una classe e la definite in 'stile.css'. Esempio: "Questo testo contiene il &lt;strong&gt;grassetto&lt;/strong&gt; e il &lt;em&gt;corsivo&lt;/em&gt; e una parola colorata di &lt;span style="colore:#f00;"&gt;rosso&lt;/span&gt;, grazie ad HTML."

##### intermezzo("Attendi qualche momento che gli occhi si abituino all'oscurità...");

Il comando intermezzo è vietato nelle istruzioni generali. Si può usare più volte e creerà una sequenza di intemezzi prima di far comparire il testo della scena. L'intermezzo è concepito come una transizione che accompagna da una scena all'altra aggiungendo più atmosfera o suspence. È permesso l'uso di HTML.

##### immagine("paesaggio.jpg");

Quando usate un'immagine, questa deve essere presente nella cartella dove è presente 'INIZIA.html'. Dovete specificare solo il nome dell'immagine e i formati supportati sono tutti quelli del vostro browser. I più comuni sono: jpg, png, gif. Usate risoluzioni omogenee e dimensioni piccole, anche se non ci sono limiti. Se inserite un nome errato di file immagine, la scena resterà eternamente in attesa di comparire: non sbagliate! Comunque non si blocca il browser, semplicemente dovete riavviare la storia con il tasto 'aggiorna'. Il motivo è che prima di far comparire tutta la scena, l'applicazione attende che siano completamente caricate tutte le immagini chiamate.

È possibile specificare forzatamente la larghezza e/o l'altezza dell'immagine, dovete usare numeri interi che corrisponderanno ai pixel che desiderate. Esempio: immagine("paesaggio.jpg", 600, 400);

##### audio("sparo.mp3");

L'audio è un file sonoro che viene eseguito una sola volta e poi si conclude, non è permesso usarlo nelle istruzioni generali. I formati supportati sono quelli del browser utilizzato, in linea di massima nomino: wav, ogg, mp3. Come per le immagini i file audio vanno posizionati nell'unica cartella esistente della storia che è quella dove si trova 'INIZIA.html'.

##### variabili("trappola attivata");

L'istruzione variabili va collocata nelle scene (meglio evitare l'inserimento nelle istruzioni generali, anche se non è vietato). L'effetto è che appena si entra nella scena viene creata la variabile "trappola attivata" (come da esempio), la si può immaginare come una bandierina che viene alzata. Attualmente può avere solo due valori: o esiste o non esiste, ma in futuro si vorrebbe ampliare con più valori. Se vogliamo cancellare una variabile è possibile usare il cancelletto: variabili("#trappola attivata"); che si può leggere: "non trappola attivata".

##### contenitore(0, "cassetto", "un coltello+una forchetta+un cucchiaio", "il coltello+la forchetta+il cucchiaio");

L'istruzione contenitore viene eseguita solo la prima volta che si incontra, viene di norma collocata nelle scene specifiche. Il primo numero può essere 0 o 1: 0 indica che il contenitore fa parte dell'ambiente, 1 indica che il giocatore se lo porta appresso (es. l'inventario, una borsa, qualcosa che tiene in bocca, ecc.). In seconda posizione va inserito il nome del contenitore, funziona da ID (identificativo) e vedremo come sarà utile. Siccome gli oggetti quando si incontrano la prima volta occorre presentarli con l'articolo indeterminativo ed in seguito bisogna nominarli con l'articolo determinativo, occorre fare un doppio elenco con i due tipi di articoli: a questa è dedicata rispettivamente la terza e quarta posizione. È necessario unire l'elenco degli oggetti con un più (+), non mettere spazi prima o dopo il più, rispettare l'ordine degli oggetti nelle due liste. È importante l'elenco degli oggetti con articolo determinativo perché funzioneranno anche da ID dell'oggetto. Infine, è possibile creare un contenitore vuoto in questo modo: contenitore(0, "l'armadio");

##### oggetti("la sigaretta@posacenere");

L'istruzione oggetti serve per creare e distruggere oggetti nei contenitori. In questo caso, si usa "la sigaretta" che va sempre scritta con l'articolo determinativo, altrimenti solo "sigaretta" sarà un oggetto diverso. Questa viene creata dentro il contenitore con nome "posacenere". La chiocciola (@) è sempre necessaria per gestire gli oggetti e riferirsi ad un contenitore. Per eliminare un oggetto e contemporaneamente crearne un altro si può scrivere: oggetti("#la sigaretta@posacenere+il mozzicone@posacenere"); Come al solito il cancelletto (#) cancella e il più (+) aggiunge ulteriori direttive.

##### rispondi("esamino il tavolo", "Sul tavolo ci sono dei documenti sparsi e una penna.");

È il comando più frequente. La prima posizione è dedicata all'input che l'utente deve scrivere, la seconda è dedicata alla risposta che riceve. In prima posizione inserire l'input in minuscolo (è strettamente raccomandato), mentre in seconda posizione la risposta può contenere tutti i caratteri, attenzione alle doppie virgolette, permesso l'uso di HTML.

Se in Lingua.equivalenze è stata inserita un'equivalenza come, per esempio ["tavolo", "tavola"], ciò comporta che scrivendo "esamino il tavolo" è come se implicitamente si fosse scritto "esamino la tavola". Gli articoli abbiamo visto che sono tutti intercambiabili, inoltre potendo sottointenderli funzionerà anche "esamino tavola". Siccome pure 'esamino' è omettibile funzionerà anche "tavola" o "tavolo". Quindi l'autore può scrivere una singola frase, ma è come se avesse inserito molte varianti.

Se si desidera mettere una propria variante (capita abbastanza di frequente) occorre usare la barra veriticale: "apro la porta con la chiave|introduco la chiave nella serratura". In questo modo, una delle due frasi (insieme a tutte le varianti automatiche) farà scattare la risposta. Infine, si può inserire in una risposta l'elenco di oggetti di un contenitore, scrivendo il nome del contenitore delimitato da due chioccole. Esempio: "Nel posacenere trovi: @posacenere@.".

##### uscita("sud", 8);

Il comando uscita è molto importante, perché ci consente di passare ad una scena ad un'altra. Senza uscite si rimane bloccati in una scena e questo può voler dire che avete vinto o avete perso, di norma. La prima posizione è dedicata al nome del punto cardinale. Teoricamente potete scrivere quel che preferite, però è necessario nelle avventure testuali dare un'idea della direzione in cui si sta andando, se si va sempre a nord oppure si compie qualche deviazione a est o a ovest. Si possono usare anche 8 punti cardinali avvalendosi di nordest, nordovest, sudest, sudovest. La coerenza dei collegamenti tra i luoghi è affidata all'autore, teoricamente si possono creare anche spazi fisicamente impossibili.

In seconda posizione va messo il numero della scena a cui volete che si vada, esiste anche una terza posizione che se non specificata ha valore predefinito 2, ma può essere: 0 (l'uscita è sempre invisibile, ovvero occorre scrivere l'input previsto o non si saprà neppure che esiste), 1 (uscita visibile se esplorata: comparirà, ma solo dopo che l'avrete visitata la prima volta, inzialmente è invisibile), 2 (è il valore predefinito, l'uscita è visibile, ma senza anticipare il nome del luogo di destinazione, quando lo si esplora comparirà anche il nome del luogo), 3 (l'uscita è sempre visibile, ma l'eventuale nome del luogo viene ignorato, anche se esplorato), 4 (l'uscita è sempre visibile e mostra sempre il nome della destinazione). Per usare l'opzione 4 occorre aggiungere un quarto parametro che è il nome della destinazione da anticipare, es.: uscita("est", 2, 4, "cucina").

Attenzione! Attualmente ci sono dei problemi di implementazione delle uscite, l'opzione 4 non esiste ancora e potrebbero esserci anomalie anche con le altre opzioni. Infine, esistono tre numeri speciali da usare in seconda posizione: 0 (è il numero della scena attuale), -1 (numero della scena precedente), -2 (numero della scena prima della precedente).

##### rispondiVai("guardo sotto il letto", "Ti inchini per guardare sotto il letto e...", 20);

Il comando 'rispondiVai' è come il comando 'rispondi', però, dopo un'attesa che viene stabilita automaticament in base alla lunghezza della risposta, si viene inviati alla scena il cui numero è specificato nella terza posizione. Volendo è possibile decidere l'attesa inserendola in quarta posizione e considerando che viene specificata in millisecondi, es.: rispondiVai("teletrasportami|teletrasporto", "Tra 5 secondi sarai riportato sull'astronave madre.", 7, 5000); Infine, se vogliamo che durante l'attesa sia possibile scrivere altro testo ed agire, allora in quinta posizione dobbiamo aggiungere 1.

##### aspettaVai(10000, 8);

Il comando 'aspettaVai', in prima posizione richiede l'attesa in millisecondi e segue il numero di scena a cui andare passato quel tempo. Questo comando lascia sempre la possibilità di fare altre azioni nel frattempo. Se inserito nelle istruzioni generali il tempo verrà contato da quando inizia la storia e solo una volta in tutto il gioco. Si potrebbe inviare il giocatore in una scena speciale e poi farlo tornare dove era grazie al numero di scena speciale -1 (scena precedente).

##### nMosseVai(3, 15);

Se vogliamo far scattare un'azione dopo un certo numero di mosse, esistono le istruzioni "nMosseQualcosa". In questo caso, nMosseVai specifica in prima posizione che dopo 3 mosse si dovrà andare alla scena indicata in seconda posizione, la 15. Se il comando è inserito dentro una scena, come si esce dalla scena smette di avere effetto e ripartirà, come fosse la prima volta, quando ci rientreremo. Se invece vogliamo un effetto duraturo, anche mentre passiamo da una scena all'altra, occorre inserirlo nelle istruzioni generali.

Esiste una terza posizione per specificare, concluse le mosse per far scattare l'azione, se debba ripetersi il ciclo o fermarsi ad un solo ciclo. I valori possono essere 0 o 1, se non si specifica nulla è sottointeso 1, ovvero la ripetizione è attiva, altrimenti occorre specificare 0 per disattivare le ripetizioni.

##### nMosseRispondi(3, "Avverti dei rumori cupi in lontananza...");

nMosseRispondi è come nMosseVai, ma invece di portare ad una scena specifica, si limita a far comparire un messaggio.

##### condizioni("leva abbassata+#i gioielli@borsa");

Il comando 'condizioni' è molto importante e ha un effetto su quasi tutti gli altri comandi. Praticamente si specificano condizioni sulle variabili e sugli oggetti. In questo caso si sta dicendo che la leva deve essere abbassata e i gioielli non devono essere nella borsa. Altre condizioni possono aggiungersi con il più (+). A questo comando deve necessariamente seguirne un altro che potrà funzionare solo se le condizioni sono soddisfatte. Solo il singolo comando successivo (a cui si consiglia di dargli una tabulazione) riceverà le condizioni, il prossimo comando ancora sarà considerato senza condizioni.

condizioni("#i gioielli@borsa");
	rispondi("esamino la borsa", "La borsa è vuota.");
rispondi("esamino la borsa", "In una tasca laterale trovi dei gioielli.")

Se vogliamo applicare le stesse condizioni a molte istruzioni, esiste la possibilità di definire un blocco. Esempio:

condizioni("leva abbassata", per =&gt; {
	rispondi("esamino la leva", "La leva è stata premuta fino in fondo e si è accesa una spia rossa.");
	nMosseRispondi(4, "Senti dei passi, forse un guardiano sta arrivando...", 0);
	nMosseVai(6, 12, 0);
	condizioni("la foto@tasca");
		rispondi("esamino la foto|osservo la foto", "Riconosci l'ambiente della foto e comprendi che devi entrare nella porta metallica.");
	rispondi("apro la porta", "La porta è chiusa e non ha serrature, ma lateralmente è presente un tastierino numerico.")
});

Come è possibile vedere, il comando 'condizioni' può essere usato dentro un blocco condizioni. Si può usare lo stile riga singola o lo stile blocco. Questa caratteristica è detta nidificazione del comando ed è supportata. Occorre imparare bene la sintassi del blocco delle condizioni. Come sempre si mette una virgola per specificare che segue la seconda posizione, poi si scrivere 'per' (nel senso di "condizioni per il seguente blocco"), si usa una freccia '=&gt;' e dentro parentesi graffe si deve scrivere l'elenco delle istruzioni a cui vogliamo applicare la condizione. Infine, dovremo chiudere il comando 'condizioni' con la solita parentesi tonda e il punto e virgola ');'. Può apparire un po' insolito, ma una volta imparato non ci sono altri aspetti inusuali per la sintassi.

Le condizioni si possono applicare ai comandi: testo(); intermezzo(); immagine(); audio(); variabili(); oggetti(); rispondi(); uscita(); rispondiVai(); nMosseVai(); nMosseRispondi();

##### _oggetti("la chiave@inventario+#la chiave@cassetto");

Il comando '_oggetti' è come il comando 'oggetti', serve per creare e cancellare oggetti in vari contenitori. Però, il trattino basso iniziale significa che '_oggetti' si aggancia al comando principale precedente. Esempio:

condizioni("la chiave@cassetto");
	rispondi("prendo la chiave", "Hai preso la chiave.");
	_oggetti("la chiave@inventario+#la chiave@cassetto");

Notare che il comando 'condizioni', usato senza blocco (per =&gt; {}), si applica alla singola riga successiva, ma siccome la riga ancora seguente è una funzione che si aggancia (_oggetti) a quella di prima (rispondi), di fatto le condizioni coinvolgono 2 righe. Il senso delle tre righe di istruzioni è questo: se la chiave è nel cassetto e l'utente scrive "prendo la chiave" allora risponde che la chiave è stata presa, crea la chiave nell'inventario e la cancella dal cassetto.

##### _variabili("#porta chiusa+allarme attivo");

Il comando _variabili, con il trattino basso ha lo stesso senso e comportamento di _oggetti, tranne per il fatto che vengono create o cancellate variabili e non oggetti.

##### scegliVai("Risorgi", -1);

Oltre all'input che il giocatore può scrivere nella casella di testo, si possono far comparire delle scelte selezionabili. A queste scelte selezionabili non si possono applicare condizioni. Nell'esempio, in prima posizione c'è il testo con cui si presenterà la scelta selezionabile e segue il numero della scena a cui si andrà cliccandoci. Il numero speciale -1 corrisponde alla scena precedente. Volendo, in terza posizione, è possibile scrivere "giustificato" o "centrato" o "destra" o "sinistra" per posizionare la scelta come si preferisce.

##### scegliRispondi("Licenza", "L'autore rilascia il gioco sotto licenza di pubblico dominio, ecc.", "centrato", "sinistra");

Il comando 'scegliRispondi' crea una scelta selezionabile che ha le caratteristiche, prima dette, delle scelte selezionabili. Questo serve a far comparire una risposta. In prima posizione va messo il testo che costituisce la scelta selezionabile, in seconda posizione la risposta che dovrà comparire (l'HTML è permesso), la terza posizione specifica l'allineamento della scelta selezionabile, la quarta posizione specifica l'allineamento della risposta.

### Istruzioni iniziali di base commentate

Quando aprite il nuovo 'scene.js' dalla cartella 'sorgente', che dovete rinonimare con il nome della vostra storia per iniziarne una nuova, troverete non poche istruzioni già inserite. Possono essere pressocché tutte comprese dopo aver letto questa guida, ma le vedremo ora nel dettaglio commentandole.

uscita("guardo|g", 0, 0);

Questa è un'uscita invisibile che porta alla scena attuale, dunque più precisamente la ricarica, ed è possibile usarla scrivendo "guardo" o "g".

rispondi("vocabolario|v", Lingua.predicati.sort().join(', '));

Questa è una riga speciale per ricevere i predicati inseriti nel vocabolario in ordine alfabetico. Se usate il vocabolario (attualmente raccomandato) non toccate questa riga, se non volete il vocabolario cancellate questa riga.

contenitore(1, "i", "", "");

Viene creato un contenitore dal nome "i" (sottointeso inventario, l'abbreviazione è stata scelta perché spesso si nomina l'inventario e così si fa prima). Il contenitore è personale grazie all'1 iniziale ed è vuoto.

rispondi("inventario", "Hai con te: @i@.");

Quando il giocatore scrive "inventario" riceve la relativa risposta. Per mostrare il contenuto di un contenitore, sotto forma di elenco di oggetti separati con la virgola, è possibile inserire nelle risposte il nome del contenitore delimitato da due chiocciole.

rispondi("nord|sud|ovest|est|giú|su", "Non è possibile procedere in quella direzione.");

Questa riga, collocata nelle istruzioni generali, viene sempre sovrascritta ogni volta che una scena specifica riporta delle uscite specifiche in una di quelle direzioni. Ma quando non c'è una direzione da prendere, allora varrà la risposta generale: "Non è possibile procedere in quella direzione.".

La riga dedicata alle istruzioni, che qui non riporto, potete personalizzarla in base a ciò che abiliterete o ad altre vostre singolari scelte sull'inventario o altro ancora.

Sono presenti anche delle risposte nel caso in cui il giocatore usa un singolo predicato previsto, ma senza usare un seguito. Si potrebbe rimuovere tutto e ottenere una risposta predefinita che è "Prova qualcos'altro..." oppure dare un consiglio sull'utilizzo di quel predicato, come si invita a fare.

## Conclusione e consigli

I comandi qui descritti non sono tutti, ma sono quelli più importanti. Ci sono alcune istruzioni ancora non pienamente funzionanti su cui si sta lavorando. È molto utile guardare avventure testuali già scritte ed anche giocarle, serve inoltre far pratica per acquisire padronanza con questi comandi e scoprire quante cose si possono fare sfruttando le loro combinazioni e le reciproche influenze. Purtroppo, servono anche nuovi automatismi per semplificare la scrittura del codice e l'ideale sarebbe arrivare ad un editor grafico che guidi l'autore nella produzione di 'scene.js'. Intanto è già possibile fare molto con la versione attuale.

