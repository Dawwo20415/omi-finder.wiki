# Goal

L'obiettivo del primo sprint sarà quello di avere il Frontend completo (esclusa la parte relativa alla mappa), il Database MongoDB operativo tramite Heroku con i dati delle zone OMI, il servizio di registrazione e autenticazione funzionante, oltre alle API per ottenere le diverse zone OMI.

# Sprint Planning

Il progetto è suddivisibile in diverse tematiche che verranno prese in considerazione singolarmente durante lo sprint. Le tematiche sono principalmente il Database, il Frontend, il servizio di registrazione e di autenticazione e l'API vera e propria. Inizialmente, sarà necessaria la creazione del database e il setup con Heroku, per permettere a tutto il team di lavorare in autonomia alle proprie task. Successivamente, si procederà con le restanti attività.
* [Sprint Backlog](https://docs.google.com/spreadsheets/d/1Qu7_hG1FxjOxss7ISELOj3r5xsttFbxC5xlC36UV1Bc/edit#gid=2004152103)
* [Burndown Chart](https://docs.google.com/spreadsheets/d/1Qu7_hG1FxjOxss7ISELOj3r5xsttFbxC5xlC36UV1Bc/edit#gid=2016195119)

# Test cases

Andavano fatti test cases??????

# Sprint review

Nel seguente sprint ci siamo concentrati sul realizzare uno scheletro funzionante dell'applicazione. Per il momento ci sono ancora delle piccole parti che non sono state rifinite (autenticazione, comunicazione tra Frontend e il resto del progetto, riempimento dati Database...) e che hanno bisogno di altro tempo per venire realizzate. Tutto questo verrà fatto nel secondo sprint, assieme a tutte le altre feature mancanti del progetto che si possono vedere qua sotto. In ogni caso l'obiettivo dello sprint è stato raggiunto ragionevolmente e si può proseguire a migliorare il progetto nel secondo sprint.

# Product backlog refinement

Nel secondo sprint verranno introdotti alcuni nuovi task fondamentali per raggiungere l'obiettivo del progetto. I diversi task sono: l'introduzione del servizio di pagamento tramite Stripe, l'identificazione della zona OMI a partire da coordinate e la geolocalizzazione con Google Maps a partire da indirizzi, la gestione del cambiamento password e il controllo di credenziali uniche quando viene effettuata la registrazione, la creazione della documentazione, e opzionalmente la pagina web della mappa.

# Sprint retrospective

Per il successivo sprint verranno raffinate le parti che sono state realizzate nello sprint corrente. Probabilmente viste le diverse tematiche del progetto (Database, Frontend, Backend e login/registrazione) è conveniente che diverse persone si occupino di diverse tematiche.

* Commento di Davide:Io ho lavorato principalmente sulla backend, in particolare il setup di heroku, il collegamento con Atlas e l'utilizzo di express per esporre le api a richieste http. Sono partito velocemente riuscendo a fare il setup sia di node.js che della repository git nei tempi previsti. Si è rilevato un problema interfacciarmi con nuovi sistemi quali heroku, Atlas e mongoose. In particolare voglio esporre un aneddoto di queste settimane di sviluppo: a mia insaputa mongoose opera in maniera non bene descritta nella documentazione, in particolare quando da node js si fa la richiesta per una **collection** e si utilizza un nome (nel mio esempio `zone-omi`) mongoose automaticamente trasforma ogni stringa in **_Plurale_** dato che questa sembra essere la sintassi standard (nel mio caso diventando `zone-omis`). Questo faceva in modo che tutte le mie richieste per la cellection specifica ritornassero nulle, e gli errori rilevati a runtime non davano luce alla situazione. Ho speso una intera giornata cercando di risolvere questo particolare problema, e sono contento di aver scoperto che [non sono solo](https://stackoverflow.com/questions/10547118/why-does-mongoose-always-add-an-s-to-the-end-of-my-collection-name). Questo evento mi ha aperto gli occhi alle catastrofi che può creare un sistema non ben documentato. La maggior parte dei miei problemi girano intorno a questo concetto. Sento che solo verso gli ultimi giorni sono veramente entrato nel mindset dello sprint. Ricalibrerò le mie aspettative ed il lavoro di cui prendere carico nel prossimo.
* Commento di Elia: ho lavorato sul setup del Database MongoDB, Heroku, e sulla realizzazione del Frontend. Il frontend è funzionante, è stato usato React.js con TypeScript e Sass, manca solamente il collegamento con il backend. L'unica sezione parte mancante è la mappa. Non ho avuto particolari difficoltà o blocchi in nessuno di questi compiti.
* Commento di Marco: mi sono concentrato sull'inserimento delle 27245 zone all'interno del Database MongoDB. Il programma di conversione dei dati è quasi completo ma necessita ancora di qualche ritocco.
* Commento di Simone: mi sono occupato della creazione del documento Users in MongoDB, oltre alla stesura del codice per la ricerca di tutti i permessi utenti (Freemium/Premium) e dei permessi di un singolo utente. Purtroppo, ho perso molto tempo nello scrivere codice in file inesistenti, oppure usando metodologie errate, per cui non sono riuscito a integrare anche le API per il Login utente e la registrazione dello stesso (due funzionalità che avrei voluto terminare prima del secondo Sprint). 