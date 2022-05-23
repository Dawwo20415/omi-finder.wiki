Questa pagina ha tutte le informazioni su come utilizzare Heroku, collegarlo alla propria repository locale, ed altre informazioni. Il nostro team su Heroku si chiama `omi-finder`, e l'applicazione che stiamo utilizzando a cui bisogna collegarsi si chiama `omi-finder-v1`, dato che senza il v1 non era disponibile. 

### Collegare la repository locale

Prima di tutto, per lavorare sulla repository locale sono necessari alcuni software da preinstallare. Questi sono [git](https://git-scm.com/downloads), [node.js](https://nodejs.org/en/) ed il client per CLI di [Heroku](https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up). Un tutorial approfondito scritto direttamente da Heroku può essere trovato [qui](https://devcenter.heroku.com/articles/getting-started-with-nodejs). Esso passa tutti i punti per attivare l'**applicazione di test** di Heroku. È quindi consigliabile iniziare con questa applicazione prima di collegarsi alla repo, per prendere la mano con l'infrastruttura ed i comandi. 

In caso si voglia usare la propria codebase, seguire il link nella sezione _**prepare the app**_ del tutorial, oppure cliccare direttamente su [questo link](https://devcenter.heroku.com/articles/preparing-a-codebase-for-heroku-deployment). In generale, la repository è stata imbastita per essere compatibile con Heroku, quindi l'unico passaggio necessario per collegare la repository locale ad Heroku è _[Create a Heroku Remote](https://devcenter.heroku.com/articles/git#create-a-heroku-remote)_.

### Considerazioni

Bisogna stare attenti che Heroku **_non supporta_** un programma Node.js che non parta dalla **root** della repository. Di conseguenza, esso dovrà sempre contenere `package.json` e il `Procfile`. Se si volesse avere una repo più ordinata, questi file devono fare riferimento a source code in **subdirectories specificate**.

Per maggiori approfondimenti basta cercare sulla documentazione/tutorial [ufficiale](https://devcenter.heroku.com/) di Heroku. 