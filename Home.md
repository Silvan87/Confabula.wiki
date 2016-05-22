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

Ogni storia risulterà una pagina html da visualizzare e con cui interagire tramite un qualsiasi browser aggiornato agli standard del Web. Tutti i file devono essere presenti nella cartella in cui si trova 'INIZIA.html', comprese le immagini e gli audio eventualmente presenti nella storia, che saranno richiamate da 'scene.js'.

## Sviluppi futuri

### Creazione di un editor

Il codice attuale è una prima stesura funzionante di Confabula: andrebbe documentato accuratamente, revisionato affinché diventi più chiaro ed efficiente, e si vorrebbe realizzare una pagina "EDITOR.html" che aiuti a generare molto più facilmente il file "scene.js" e dunque a generare un'intera avventura testuale. Sulla quale si potrà sempre intervenire manualmente per interventi più accurati e personali.

### Generazione di un file unico

Attualmente tutti i file che compongono una storia vanno raccolti insieme in un'unica cartella, ma esiste la possibilità di includerli fisicamente tutti dentro al file "INIZIA.html", che potrebbe ricevere il nome della storia "La mia storia.html" e diventare una sorta di eseguibile su browser. Il file sarà grande qualche centinaio di KB per le storie più semplici, ma anche dovesse raggiungere la dimensione di pochi MB risulterà eseguibile senza alcun problema considerando le notevoli dimensioni della memoria RAM oggi.

### Nuove funzioni

Attualmente è possibile scrivere storie piuttosto interessanti ed articolate, però sono necessarie ulteriori funzioni come il salvataggio e il caricamento della partita, la gestione degli eventi casuali, la possibilità di abbandonare oggetti, nuovi comportamenti per la visualizzazione del nome dei luoghi non ancora visitati, il supporto di espressioni equivalenti anziché delle sole parole equivalenti (spesso usate per creare sinonimi) ed altro che potrà risultare utile.

### Migliori automatismi

Ci sono funzionalità che seppure supportate richiedono comandi ridondanti e noiosi, come nel caso della gestione degli oggetti, ed è necessario introdurre più automatismi per facilitare la creazione di nuovi comportamenti per gli oggetti e per le scene. Inoltre, occorre introdurre nuovi simboli per gestire le espressioni in lingua naturale ed evitare specifiche ridondanti.