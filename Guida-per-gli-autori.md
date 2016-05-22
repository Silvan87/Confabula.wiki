## Requisiti

Gli autori di avventure testuali che intendono utilizzare Confabula è sufficiente che imparino i comandi descritti in questa guida. Non è necessario conoscere JavaScript e, per quanto possa tornare utile, nemmeno HTML e CSS sono requisiti necessari. Attualmente non esiste un editor grafico per scrivere le storie interattive e quindi occorre lavorare con un editor di testo che colori il codice. Potete usare il vostro editor preferito o in alternativa utilizzare Notepad2-mod: http://xhmikosr.io/notepad2-mod/ con le impostazioni e i colori personalizzati salvati nel file 'notepad2.ini' reperibile sotto la cartella 'strumenti'.

## Come iniziare

Il primo passo è scaricare il codice sorgente dell'ultima versione rilasciata. Nel caso di applicazioni JavaScript il codice sorgente è al tempo stesso l'applicazione eseguibile. Per creare e distribuire la vostra avventura testuale dovete copiare la cartella 'sorgente' dove preferite, rinominarla dandogli il nome della vostra storia (es. "La grande avventura") e dentro troverete 4 file:

- INIZIA.html vi serve solo per fare 2 click e avviare la storia nel browser (è necessario usare Firefox o Chrome od Opera, perché Explorer e Safari non supportano una caratteristica che si è deciso di utilizzare, ma entro un tempo ragionevole è facile che il supporto sarà completo ovunque).

- interprete.js serve per far funzionare la storia ed è sufficiente che sia presente: non vi servirà mai modificarlo o capirlo ed è anche il file più complesso di Confabula, nonché il suo "cervello".

- stile.css non è obbligatorio modificarlo, ma quasi chiunque vorrà personalizzare i colori e il carattere del testo. Aprendolo potete vedere che ci sono due parti: la prima in alto è quella che vorrete personalizzare, mentre la seconda in basso che inizia con /* Impostazioni raccomandate */ è quella che potete ignorare.

- scene.js accoglierà il lavoro principale (pressocché totale) dell'autore di una nuova storia interattiva e per scriverci correttamente dentro occorre imparare ad usare una serie di istruzioni e comprendere alcuni aspetti della logica dell'applicazione. L'apprendimento non è banale, ma non è nemmeno complicato, e si intende fornirlo tramite questa guida.

## Personalizzare lo stile

Dentro il file 'stile.css' prima presentato, nella parte iniziale che interessa all'autore, per ogni parametro da impostare c'è un breve commento che vi spiega quale aspetto modificherete. I colori sono definiti con 6 caratteri esadecimali preceduti da cancelletto (es. #000000). I primi due riguardano il colore rosso (R), i secondi due il colore verde (G) e gli ultimi due il colore blu (B). Per approfondire i colori esadecimali RGB potete leggere qui: http://riemann.unica.it/studenti/guida/colori.html - Talvolta i colori sono definiti con 3 caratteri ed è sottintesa la loro duplicazione, quindi è come se fossero 6 caratteri, per esempio, #c70 corrisponde a #cc7700. La dimensione del carattere e della larghezza della storia è espressa in pixel e sarà sufficiente modificare il numero che trovate.

Se avete una conoscenza approfondita di CSS3 potrete impostare @font-face (necessario nel caso in cui non userete un carattere standard) e fare interventi molto più profondi e raffinati.

## Scrivere l'avventura testuale