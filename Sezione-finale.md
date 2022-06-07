# Diagramma infrastrutturale del deploy finale, CI/CD, stack tecnologico utilizzato
Il frontend è stato realizzato utilizzando React con Typescript e Sass. Il frontend ha diverse pagine:
- la homepage da cui si può cercare una zona OMI a partire da un indirizzo stradale
- le pagine di login, registrazione, recupero password (ancora non funzionante) e area privata (non contiene nulla per il momento)
- la pagina di documentazione
- la mappa non ancora implementata

Come database non relazionale abbiamo utilizzato MongoDB su consiglio dei professori, con l'aiuto della libreria mongoose. Il backend è stato interamente sviluppato con node.js in Javascript. Abbiamo utilizzato il modulo express per gestire le richieste http. Per collegare i vari componenti tra di loro abbiamo sviluppato delle interfacce personalizzate, per quanto semplici, astraendo al meglio delle nostre capacità per rendere il codice leggibile e comprensibile in maniera relativamente facile per chi è familiare con le varie componenti a sé stanti. I test sono stati fatti utilizzando Jest. Per il sistema di Continuous Integration abbiamo deciso di utilizzare GitHub Actions, ci è sembrata un'opzione più adatta a Travis e ha fornito il bonus di non dover espandere il software su una infrastruttura extra. Il software è infine hostato su heroku. 


# Conclusioni
Questa esperienza è stata molto positiva, istruttiva e interessante per tutti quanti, abbiamo imparato a lavorare in gruppo, come organizzarci in modo agile, e molti tool nuovi e interessanti per sviluppare software un domani. Nonostante i diversi ostacoli e frustrazioni che potevano capitare ogni tanto, siamo molto felici di essere riusciti a portare fino in fondo questo progetto, nella speranza che possa migliorare ulteriormente nel tempo.