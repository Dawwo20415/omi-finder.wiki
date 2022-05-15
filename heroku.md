Questa pagina ha tutte le informazioni su come utilizzare heroku, collegarlo alla propria repository locale, ed altre informazioni. Il nostro team su heroku si chiama `omi-finder` e l'applicazione che stiamo utilizzando a cui bisogna collegarsi si chiama `omi-finder-v1` dato che senza il v1 non era disponibile. 

### Collegare la repo locale

Prima di tutto per lavorare sulla repo locale sono necessari alcuni software da avere preinstallati. Questi sono [git](https://git-scm.com/downloads), [node.js](https://nodejs.org/en/) ed il client per CLI di [Heroku](https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up). Un tutorial approfondito scritto direttamente da Heroku può essere trovato [qui](https://devcenter.heroku.com/articles/getting-started-with-nodejs). Questo tutorial passa tutti i punti per attivare l'**applicazione di test** di heroku, è consigliabile provare con questa applicazione prima di collegarsi a questa repo per prendere la mano con l'infrastruttura ed i comandi. 

In caso si voglia usare la propria codebase seguire il link nella sezione _**prepare the app**_ del tutorial oppure cliccare direttamente su [questo link](https://devcenter.heroku.com/articles/preparing-a-codebase-for-heroku-deployment). In generale ho già sistemato la repo per essere compatibile con Heroku, quindi l'unico step necessario per collegare la repository locale ad heroku è lo step _[Create a Heroku Remote](https://devcenter.heroku.com/articles/git#create-a-heroku-remote)_.

### Considerazioni

Bisogna stare attenti che Heroku **_non supporta_** un programma node js che non parta dalla **root** della repository. Quindi il root della repository deve sempre contenere `package.json` e il `Procfile`. se si vuole poi avere la repo più ordinata, questi file devono fare riferimento a source code in **subdirectories specificate**.

Per maggiori approfondimenti basta cercare sulla documentazione/tutorial [ufficiale](https://devcenter.heroku.com/) di heroku. 