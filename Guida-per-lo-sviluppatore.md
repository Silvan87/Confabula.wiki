## Fase di transizione

L'applicazione JavaScript è in una fase di transizione, occorre passare da una prima discreta (e comunque funzionante) stesura del codice ad un codice maturo e ben documentato. La creazione di questa guida rifletterà lo stato di transizione, ovvero nel ripercorre il codice si descriveranno i vari aspetti dell'applicazione ed eventualmente si riprogetteranno con una logica migliore. Appena stabilita la logica "definitiva", qui sulla guida, si interverrà sul codice per aggiornarlo effettivamente alle nuove e più mature scelte.

## Requisiti

Lo sviluppatore deve conoscere gli standard HTML5 e CSS3, almeno nei loro aspetti fondamentali, e deve possedere un'approfondita conoscenza di JavaScript, precisamente la versione EcmaScript 5 e si è deciso di utilizzare anche le "arrow functions" di EcmaScript 6 (supportate da Firefox, Chrome, Opera, ma non da Explorer e Safari che si ipotizza si aggiorneranno presto).

## Oggetti principali

### INIZIA.html

Tutta l'avventura testuale, attraverso le tante interazioni storia-giocatore, tecnicamente consiste in una continua modifica dell'unica pagina html esistente, ovvero 'INIZIA.html'.

Il titolo del documento (document.title) è un generico "Avventura testuale" perché è preferibile lasciare 'INIZIA.html' sempre immutata e affidare la modifica a 'scene.js'. La codifica del testo è "utf-8", vengono collegati i file 'stile.css', 'interprete.js' e 'scene.js'. Al caricamento della pagina viene caricata la scena 1, il cui numero è speciale perché comporta l'azzeramento di tutte le variabili e dunque la possibilità di iniziare una nuova partita.

Abbiamo alcuni blocchi div dedicati all'esecuzione degli audio (id #audio), al testo della scena (id #testo), alla casella di input in cui scrive l'utente (id #input) e alle scelte selezionabili (id #scelte).

La casella di input contiene un importante evento: il controllo dell'input dell'utente ogni volta che viene premuto invio a cui seguirà l'eventuale esecuzione di un'azione. Persino le scelte selezionabili, per omogeneità di gestione, simulano l'inserimento di un testo specifico da parte dell'utente e l'invio. Un ultimo evento secondario è la perdita del focus della casella di input che lo recupera automaticamente dopo 2 secondi. Questo è importante per evitare che, in certi casi, l'utente debba cliccare sulla casella per poter riprendere a scrivere.

### L'oggetto Scena

Nell'interprete esisterà l'oggetto Scena che permetterà di cambiare ogni aspetto della pagina html e che memorizzerà tutte le variabili di rilevanza attuale.