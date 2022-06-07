# Goal

L'obbiettivo del secondo sprint è quello di ottenere un prodotto funzionante che abbia come minimo il 90% delle funzionalità non opzionali che ci siamo preimpostati. Cominciamo questo sprint abbastanza indietro. Puntiamo, quindi, ad avere una velocità media leggermente più alta di quella dello scorso sprint, rivalutando alcuni degli obbiettivi e delle features previste lo scorso sprint utilizzando le informazioni ottenute, per rimettere in prospettiva la quantità di sviluppo di questo sprint. 

# Sprint Planning 

In questo sprint abbiamo deciso di partire col recuperare le parti che non abbiamo completato nel precedente Sprint e successivamente di concentrarci sulla integrazione dei vari elementi per poter costruire un prodotto funzionante. Il focus factor dello scorso sprint è stato del 70%, che in retrospettiva non è male. Lo scorso sprint abbiamo utilizzato un approccio conservativo allocandogli solo 50 story points, pensando di poi andare meglio nel secondo. Il risultato di 35 story points completati ci ha colpito ed è stato inaspettato, abbiamo capito immediatamente di dover cambiare approccio per questo sprint dato che abbiamo 70 story points da completare. Abbiamo quindi rivisto le task e rivalutato priorità e valori arrivando al backlog attuale. 

 + [Sprint Backlog e Burndown chart](https://docs.google.com/spreadsheets/d/1Qu7_hG1FxjOxss7ISELOj3r5xsttFbxC5xlC36UV1Bc/edit#gid=1899345561)

# Test cases 

Abbiamo fatto 2 suite di testing una per la connessione mongoose-atlas e una per le funzioni relativi alla autenticazione.

  * I test per la connessione tra mongoose e atlas sono pochi ma
  * I test per la la gestione utenti sono stati fatti principalmente per verificare i possibili problemi lato registrazione e login di un nuovo utente, principalmente usando indirizzi email, username o password errati. 

# Sprint review 

Il risultato ottenuto alla fine dello sprint è molto positivo, alcune parti non sono state implementate a causa della mancanza di tempo ma in generale gli obiettivi che erano stati prefissati sono stati raggiunti. Alcune parti che probabilmente devono essere riviste in futuro se si vuole migliorare ulteriormente l'applicazione sono l'integrazione del servizio di pagamento Stripe, qualche rifiniturà al processo di autenticazione (cambio password, token, recupero password, ecc...), ma oltre a questo non ci sono particolari lacune.

# Product backlog refinement

Il tasso di completamento dello sprint 1 ed il quantitativo di lavoro ancora da fare erano chiara indicazione che il progetto aveva bisogno di una revisione completa, quindi abbiamo ridefinito le task associate per essere meno ambiziose e più specifiche, anche grazie alla conoscenza acquisita sui sistemi del software nello sprint 1. A parte T30 e T34, che sono stati aggiunti dopo la sessione di planning in concomitanza con le lezioni sugli argomenti rispettivi, le task da T23 a T35 sono conseguenza delle informazioni che abbiamo ottenuto dallo sprint 1. 

# Sprint retrospective 

Purtroppo per mancanza di tempo materiale non siamo stati in grado di integrare il sistema di pagamento di stripe ma siamo riusciti a costruire un prodotto che fornisce il servizio inizialmente inteso tramite API, permette di testare la funzione di base tramite sito web e la registrazione ed autenticazione degli utenti. Seguono dei commenti da parte di ogni membro del gruppo:
  * [209273] Davide Mongera: Nel mio settore questo sprint è andato decisamente meglio dello scorso. La non-familiarità con le infrastrutture di node.js e JavaScript è stato, in retrospettiva, il fattore critico nella lentezza del mio sviluppo. In questo sprint ho dovuto interfacciarmi con due nuove infrastrutture (Jest e GitHub Actions) che per fortuna si sono rivelate meglio documentate e più facili da utilizzare. Nonostante come nello scorso sprint mongoose si è dimostrato l'anello debole della catena per colpa di alcune incompatibilità con il workflow di Jest che però sono state risolte in una giornata di lavoro. In generale quello che ritengo più utile per il resto della mia carriera di sviluppo è la comprensione delle GitHub actios, sono molto interessato ad espandere la mia conoscenza su questo argomento, e vedere i vari modi in cui le interazioni con git possono essere automatizzate.
  *  [209036] Pugliese Simone: Il mio sprint è iniziato con la consapevolezza di dover risolvere tutti i problemi avuti nella parte precedente, utilizzando ancora di più la metodologia agile e lavorando nella stessa branch di tutti gli altri. Ho quindi avuto qualche rallentamento tecnico per via di Promises che non avevo pensato essere tali, oppure per errori miei (come un campo denominato in modo errato), ma nel complesso è andato come nei piani. Mi sono focalizzato principalmente nella scrittura e nei test delle API utente (login, registrazione, modifica password, verifica che un utente fosse Freemium/Premium). Nel complesso, questo secondo sprint è stato molto più omogeneo e meglio organizzato, e i risultati sono stati visibili. 
  *  [209613] Elia Tomaselli: in questo sprint mi sono occupato di collegare le diverse parti che sono state realizzate nello scorso sprint (backend, frontend, autenticazione, geolocalizzazione, API...). È stato veramente molto soddisfacente vedere come tutto poco alla volta prendesse forma, e come tutto funzionasse come avevamo previsto. Mi ha colto molto alla sprovvista invece l'implementazione dell'autenticazione, ci ho messo svariate ore di lavoro ad implementarla e pensavo ci avrei messo molto meno. Sono molto soddisfatto di quello che siamo riusciti a fare. L'applicazione è in uno stato molto buono a parer mio.  