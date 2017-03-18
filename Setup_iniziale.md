# Setup iniziale

> In 7 comodi passi

Si tratta di una guida estremamente veloce per installare e far girare il tema.
Per approfondire sono disponibili dei link alle altre pagine dedicate della
wiki.

## Prerequisiti

1. [WordPress](WordPress.md)
2. [Composer](Composer.md)
3. [Node js](Node-js.md)
4. [Grunt](Grunt.md) cli

## Procedimento

1. Installare [WordPress](Wordpress.md)
2. Clonare il tema nella cartella `path/to/wordpress/wp-content/themes/`
3. Installare le dipendenza di [Composer](Composer.md) con
```
$ composer install
```
4. Installare le dipendenze di [Node](Node-js.md)
```
$ npm install
```
5. Assicurarsi di aver installato [Grunt](Grunt.md)
6. Eseguire
```
$ grunt build
```
per compilare tutti gli asset del tema
7. Eseguire:
```
$ grunt watch
```
per far si che grunt auto-compili gli asset ogni volta che questi vengono
modificati
