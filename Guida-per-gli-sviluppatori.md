## Requisiti

Lo sviluppatore deve conoscere gli standard HTML5 e CSS3, almeno nei loro aspetti fondamentali, e deve possedere un'approfondita conoscenza di JavaScript, precisamente la versione EcmaScript 5 e si è deciso di utilizzare anche le "arrow functions" di EcmaScript 6 (supportate da Firefox, Chrome, Opera, ma non da Explorer e Safari che si ipotizza si aggiorneranno in un tempo ragionevole).

Si consiglia di leggere la pagina Consigli di programmazione: https://github.com/Druido87/Confabula/wiki/Consigli-di-programmazione

## Oggetti principali

### INIZIA.html

Tutta l'avventura testuale, attraverso le tante interazioni storia-giocatore, tecnicamente consiste in una continua modifica dell'unica pagina html esistente, ovvero 'INIZIA.html'.

Il titolo del documento (document.title) è un generico "Avventura testuale" perché è preferibile lasciare 'INIZIA.html' sempre immutata e affidare la modifica a 'scene.js'. La codifica del testo è "utf-8", vengono collegati i file 'stile.css', 'interprete.js' e 'scene.js'. Al caricamento della pagina viene caricata la scena 1, il cui numero è speciale perché comporta l'azzeramento di tutte le variabili e dunque la possibilità di iniziare una nuova partita.

Abbiamo alcuni blocchi div dedicati all'esecuzione degli audio (id #audio), al testo della scena (id #testo), agli intermezzi di testo tra una scena e l'altra (id #intermezzo), alla casella di input in cui scrive il giocatore (id #input) e alle scelte selezionabili (id #scelte).

La casella di input contiene un importante evento: ogni volta che viene premuto invio, si controlla l'input inserito dall'utente per eseguire eventualmente un'azione. Un ultimo evento secondario è la perdita del focus della casella di input che lo recupera automaticamente dopo 2 secondi. Questo è importante per evitare che, in certi casi, l'utente debba cliccare sulla casella per poter riprendere a scrivere.

### L'oggetto Scena

Nell'interprete esisterà l'oggetto Scena che permetterà di cambiare ogni aspetto della pagina html, dunque sarà dedicato principalmente a manipolare 'INIZIA.html'.

### L'oggetto Storia

L'oggetto Storia contiene tutte le variabili e le impostazioni che, una volta avviata la storia, devono continuare a valere anche passando da una scena all'altra.

### L'oggetto Lingua

'Lingua' diventerà sempre più specificatamente una libreria per gestire la lingua naturale italiana. Attualmente consente di specificare i predicati disponibili nella storia e quali espressioni sono equivalenti (utile sia per definire sinonimi che per ottenere gli stessi effetti con l'uso della prima persona o dell'imperativo).

### Gli oggetti Azioni e Condizioni

Per quanto logicamente si potevano inserire le azioni negli oggetti Scena e Storia, praticamente risultava scomodo, così si è preferito ricorrere all'oggetto "insieme delle azioni" con nome Azioni e dedicare all'oggetto Condizioni la verifica della presenza di oggetti (quelli che si incontrano nella storia) nei giusti contenitori e della presenza di variabili impostate. Fa eccezione, sempre per ragioni di comodità, la verifica dell'input dell'utente che non è affidata all'oggetto Condizioni, ma all'oggetto Scena.

### Funzioni secondarie

### Funzioni per definire le impostazioni iniziali delle scene

### Funzioni per lasciare istruzioni sul comportamento delle scene