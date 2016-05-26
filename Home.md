## Introduzione

Confabula nasce come libreria di funzioni per facilitare la scrittura di avventure testuali. Può interessare sia agli appassionati storici, sia a chi desidera approfondire l'elaborazione della lingua naturale. La principale interazione con l'applicazione sarà tramite testo scritto in forma libera e l'intenzione è quella di ampliare le capacità di "comprensione" degli input testuali dell'utente.

## Distribuzione dell'interprete e delle storie

Confabula serve per distribuire storie interattive in formato HTML con tutti gli eventuali file annessi (CSS, JS, immagini, ecc.). Usare HTML permette l'esecuzione su qualsiasi computer dotato di un browser aggiornato agli standard del Web e dunque un'esecuzione multipiattaforma (ovvero su tutti i sistemi operativi con postazione desktop o mobile) e locale (senza la necessità di ricevere un servizio da remoto).

La creazione delle storie avverrà tramite un semplice editor di testo che supporti la colorazione del codice HTML, CSS e JavaScript, o direttamente tramite browser, attraverso un'interfaccia di guida che forse sarà sviluppata nelle future versioni. Consiglio l'editor Notepad2-mod (con code folding e altre funzioni per programmatori): http://xhmikosr.io/notepad2-mod/ e di utilizzare le impostazioni e i colori personalizzati salvati nel file 'notepad2.ini' reperibile sotto la cartella 'strumenti'.

## Struttura dell'applicazione

### Interprete

Confabula è essenzialmente una libreria di funzioni JavaScript contenuta nel file 'interprete.js'. L'interprete consente di eseguire le avventure testuali, ma anche di crearle con relativa facilità avvalendosi di istruzioni secondo lo stile "FaiQuestaCosa(dettaglio1, dettaglio2, ecc.);".

### Scene

La descrizione della storia interattiva, o potremmo dire il suo codice sorgente, è contenuto nel file 'scene.js'. Si consideri che una scena non è un luogo da cui spostarsi verso un altro luogo, ma una situazione in cui accadono determinate cose e possono esistere più scene per uno stesso luogo, anche se spesso vale l'associazione "un luogo, una scena", dipende dalle scelte dell'autore.

### Stile

La storia avrà semplici aspetti grafici, come colori, carattere del testo, paragrafi adatti a visualizzare ASCII art, eventualmente immagini e suoni, ecc. La grafica è definita nel file 'stile.css' e quindi offre tutte le potenzialità di CSS3, tra cui le animazioni, anche se l'uso più ordinario è molto basilare. Infine, i 3 file presentati dedicati all'interprete, alle scene e alla grafica sono inseriti in 'INIZIA.html'.

### Contenitore

Ogni storia risulterà una pagina html da visualizzare e con cui interagire tramite un qualsiasi browser aggiornato agli standard del Web. Tutti i file devono essere presenti nella cartella in cui si trova 'INIZIA.html', comprese le immagini e gli audio eventualmente presenti nella storia, che saranno richiamate da 'scene.js'. Il file 'INIZIA.html' in futuro diventerà il contenitore di tutti gli altri file e non servirà più collocarli in una cartella dedicata alla storia.

## Iniziare a scrivere storie o contribuire alla programmazione

Confabula potrebbe interessarvi perché volete scrivere una vostra avventura testuale oppure perché volete studiare i meccanismi di gestione della lingua naturale. Se siete dei potenziali scrittori potete proseguire con la [Guida per gli autori](https://github.com/Druido87/Confabula/wiki/Guida-per-gli-autori). Invece, se volete contribuire allo sviluppo dell'applicazione e delle sue librerie potete proseguire con la [Guida per gli sviluppatori](https://github.com/Druido87/Confabula/wiki/Guida-per-gli-sviluppatori).