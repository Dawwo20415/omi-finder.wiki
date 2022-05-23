# Contributors

Questo è un elenco di tutti i contributori a questo repository con un collegamento al loro account github:

* [Davide Mongera](https://github.com/Dawwo20415) [209273];
* [Marco Conti](https://github.com/Marco95conti) [182438];
* [Elia Tomaselli](https://github.com/Elia-Tomaselli) [209613];
* [Simone Pugliese](https://github.com/PyQio) [209036];

# Project Idea

Per l’Italia, i dati delle zone territoriali omogenee (zone OMI) sono gestiti dall’Agenzia delle Entrate tramite l’Osservatorio del Mercato Immobiliare italiano. Una zona OMI è una zona delimitata da un perimetro poligonale all’interno di un comune, dove vengono impostati 2 valori di minimo e massimo, che indicano il costo in euro per unità di superficie in mq. Le quotazioni OMI, aggiornate ogni semestre, sono relative ai comuni censiti negli archivi catastali. È quindi possibile che l’elenco dei comuni presenti in Banca Dati differisca nei diversi semestri per effetto di variazioni circoscrizionali (soppressione/costituzione di nuovi comuni).
Lo scopo generale di questo progetto è quello di sviluppare una piattaforma (denominata OMI Finder) che renda i dati delle zone territoriali omogenee (zone OMI) offerti dall’Osservatorio del Mercato Immobiliare dell’Agenzia delle Entrate semplici, intuitivi e rapidi. I vari attori che sfrutteranno le funzionalità e i servizi offerti dalla piattaforma potranno trovare, in base alle loro necessità, diversi dati pre-elaborati dal software proprietario, sempre pronti all’uso. 

# Descrizione della Repo

Per organizzare la repository, abbiamo deciso di utilizzare il **Feature Branch Flow**, dato che per un progetto così piccolo il Gitflow Workflow sembrava più di intralcio che di aiuto nel nostro sviluppo. La nostra repository parte dalla creazione dei vari diagrammi preparativi alla fase di sviluppo,  le cartelle [Diagrams](https://github.com/Dawwo20415/omi-finder/tree/main/Diagrams), [Media](https://github.com/Dawwo20415/omi-finder/tree/main/Media) e [Deliverables](https://github.com/Dawwo20415/omi-finder/tree/main/Deliverables) contengono rispettivamente i diagrammi UML sorgente, gli screenshot e gli export in SVG per i documenti ed i PDF dei render finali per ogni deliverable consegnato. A parte i classici file `README.md` e `.gitignore`, poco rimane. Tutti i source file di codice sono nella cartella Software, che è stata divisa in 2 sottocartelle: [FrontEnd](https://github.com/Dawwo20415/omi-finder/tree/development/Software/FrontEnd) e [BackEnd](https://github.com/Dawwo20415/omi-finder/tree/development/Software/BackEnd).  Queste cartelle conterranno tutti i file rilevanti per quella particolare sezione del software. La cartella [_Frontend](https://github.com/Dawwo20415/omi-finder/tree/development/_Frontend) è un **outlier**, dato che contiene i file di un prototipo di frontend che non abbiamo avuto l’occasione di implementare con il resto del software, questo artefatto è stato portato da commit precedenti e non è stato ancora cambiato. Al primo momento libero i contenuti di questa cartella verranno integrati con il resto del software e migrati alla cartella [Software/FrontEnd](https://github.com/Dawwo20415/omi-finder/tree/development/Software/FrontEnd). I file liberi nella root della cartella non appartenenti ai sistemi di Git sono quelli necessari alla funzione di Heroku, vale a dire: `Procfile` e `package.json`.

# Links

* [Sezione Generale](https://github.com/Dawwo20415/omi-finder/wiki/Sezione-generale)
* [Sprint #1](https://github.com/Dawwo20415/omi-finder/wiki/Sprint-1)
* [Sprint #2](https://github.com/Dawwo20415/omi-finder/wiki/Sprint-2)
* [Sezione Finale](https://github.com/Dawwo20415/omi-finder/wiki/Sezione-finale)

# Argomenti

* [Heroku](https://github.com/Dawwo20415/omi-finder/wiki/heroku)
* [Apiary](https://app.apiary.io/omifinder/editor)