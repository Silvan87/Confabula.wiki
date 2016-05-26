### Creazione di un editor grafico

Il codice attuale è una seconda stesura funzionante di Confabula: la documentazione è in corso di realizzazione, serve realizzare ulteriori importanti funzioni e, in futuro, si vorrebbe realizzare una pagina "EDITOR.html" che aiuti a generare molto più facilmente il file "scene.js" e dunque a generare un'intera avventura testuale. La quale si potrà sempre modificare manualmente per interventi più accurati e personali.

### Generazione di un file unico

Attualmente tutti i file che compongono una storia vanno raccolti insieme in un'unica cartella, ma esiste la possibilità di includerli fisicamente tutti dentro al file "INIZIA.html", che potrebbe ricevere il nome della storia "La mia storia.html" e diventare una sorta di eseguibile su browser. Il file sarà grande qualche centinaio di KB per le storie più semplici, ma anche dovesse raggiungere la dimensione di pochi MB risulterà eseguibile senza alcun problema considerando le notevoli dimensioni della memoria RAM oggi.

### Mascheramento di immagini e testo

Quando sarà realizzato un unico file che contiene immagini e testo della storia, oltre ad altri file utili, le immagini saranno codicate in base 64 e il testo sarà criptato in modo semplice. Così, non sarà possibile scoprire dettagli sull'avventura testuale, anche aprendo il codice della pagina. Questo non darà una garanzia assoluta di protezione, che comunque non si intende offrire, ma sarà un forte dissuasivo dal cedere allo spoiler.

### Nuove funzioni

Attualmente è possibile scrivere storie piuttosto interessanti ed articolate, però sono necessarie ulteriori funzioni come il salvataggio e il caricamento della partita, la gestione degli eventi casuali, la possibilità di abbandonare oggetti, nuovi comportamenti per la visualizzazione del nome dei luoghi non ancora visitati, il supporto di espressioni equivalenti anziché delle sole parole equivalenti (spesso usate per creare sinonimi) ed altro che potrà risultare utile.

### Migliori automatismi

Ci sono funzionalità che seppure supportate richiedono comandi ridondanti e noiosi, come nel caso della gestione degli oggetti, ed è necessario introdurre più automatismi per facilitare la creazione di nuovi comportamenti per gli oggetti e per le scene. Inoltre, occorre introdurre nuovi simboli per gestire le espressioni in lingua naturale ed evitare specifiche ridondanti.