# Folder structure

**Abstract**: Per potersi muovere con tranquillità nel progetto, ecco una descrizione delle
cartelle.

Un progetto Theine 1, di base, si presenta così:

```
├── app/
├── config/
├── docs/
├── public/
├── src/
├── vendor/
├── .babelrc
├── .gitignore
├── Gruntfile.js
├── README.md
├── composer.json
├── composer.lock
├── functions.php
├── index.php
├── package.json
└── style.css
```

Mentre un progetto Theine 2 si presenta così:

```
├── app/
├── config/
├── docs/
├── log/
├── public/
├── src/
├── test/
├── vendor/
├── .gitignore
├── composer.json
├── composer.lock
├── functions.php
├── index.php
├── README.md
└── style.css
```

La mancanza dei file `.babelrc`, `Gruntfile.js` e `package.json` in Theine 2 può essere ignorata.

  * `app/` contiene il codice di Theine
  * `config/` contiene i file di configurazione
  * `docs/` contiene la documentazione PHP in formato HTML
  * `public/` contiene gli assets (sia i sorgenti che le versioni compilate)
  * `src/` contiene il codice PHP per quel sito specifico (controller &
      servizi, principalmente)
  * `test/` (solo Theine 2) contiene i test PHPUnit
  * `vendor/` contiene il codice scaricato da [Composer](https://github.com/loppure/theme/wiki/Composer)
  * `.babelrc` contiene delle informazioni (in json) per [Babel](https://github.com/loppure/theme/wiki/Babel)
  * `.gitignore` contiene un file che informa [git](https://github.com/loppure/theme/wiki/Git) di quali file ignorare.
      Maggiori informazioni si possono trovare nella pagina della wki dedicata a git.
  * `composer.json` contiene la lista delle dipendenze di PHP
  * `composer.lock` contiene l'esatta versione delle dipendenze PHP in uso
  * `function.php`:
    - in Theine 1: inizializza il tema e carica tutte le componenti
    - in Theine 2: sostanzialmente inutile
  * `index.php`: obbligatorio per WordPress, inoltre:
    - in Theine 1: lancia il sistema di routing
    - in Theine 2: inizializza il Kernel
  * `style.css`: viene usato solo per informare WordPress della presenza del tema

Si consiglia quindi, anche in fase di testing, di mantenere un certo ordine.
Tutte le componenti PHP vanno sviluppate nella cartella `src` (o incluse con
composer nella `vendor`) e richiamate nel file `function.php` (Theine 1) o via
file di configurazione (Theine 2).
