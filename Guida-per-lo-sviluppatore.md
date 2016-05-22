## Requisiti

Lo sviluppatore deve conoscere gli standard HTML5 e CSS3, almeno nei loro aspetti fondamentali, e deve possedere un'approfondita conoscenza di JavaScript, precisamente la versione EcmaScript 5 e si è deciso di utilizzare anche le "arrow functions" di EcmaScript 6 (supportate da Firefox, Chrome, Opera, ma non da Explorer e Safari che si ipotizza si aggiorneranno in un tempo ragionevole).

## Oggetti principali

### INIZIA.html

Tutta l'avventura testuale, attraverso le tante interazioni storia-giocatore, tecnicamente consiste in una continua modifica dell'unica pagina html esistente, ovvero 'INIZIA.html'.

Il titolo del documento (document.title) è un generico "Avventura testuale" perché è preferibile lasciare 'INIZIA.html' sempre immutata e affidare la modifica a 'scene.js'. La codifica del testo è "utf-8", vengono collegati i file 'stile.css', 'interprete.js' e 'scene.js'. Al caricamento della pagina viene caricata la scena 1, il cui numero è speciale perché comporta l'azzeramento di tutte le variabili e dunque la possibilità di iniziare una nuova partita.

Abbiamo alcuni blocchi div dedicati all'esecuzione degli audio (id #audio), al testo della scena (id #testo), agli intermezzi di testo tra una scena e l'altra (id #intermezzo), alla casella di input in cui scrive l'utente (id #input) e alle scelte selezionabili (id #scelte).

La casella di input contiene un importante evento: ogni volta che viene premuto invio, si controlla l'input inserito dall'utente per eseguire eventualmente un'azione. Un ultimo evento secondario è la perdita del focus della casella di input che lo recupera automaticamente dopo 2 secondi. Questo è importante per evitare che, in certi casi, l'utente debba cliccare sulla casella per poter riprendere a scrivere.

### L'oggetto Scena

Nell'interprete esisterà l'oggetto Scena che permetterà di cambiare ogni aspetto della pagina html, dunque sarà dedicato principalmente a manipolare 'INIZIA.html'.

### L'oggetto Storia

L'oggetto Storia contiene tutte le variabili e le impostazioni che, una volta avviata la storia, devono continuare a valere anche passando da una scena all'altra.