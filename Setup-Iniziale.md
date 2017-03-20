> In 7 comodi passi

Si tratta di una guida estremamente veloce per installare e far girare il tema.
Per approfondire sono disponibili dei link alle altre pagine dedicate della
wiki.

## Prerequisiti

1. [WordPress](https://github.com/loppure/theme/wiki/WordPress)
2. [Composer](https://getcomposer.org/)
3. [Node js](https://nodejs.org/)
4. [Grunt](https://gruntjs.com/) cli

## Procedimento

1. Installare [WordPress](https://github.com/loppure/theme/wiki/Wordpress)
2. Clonare il tema nella cartella `path/to/wordpress/wp-content/themes/`
3. Installare le dipendenza di [Composer](https://getcomposer.org) con
```
$ composer install
```
4. Installare le dipendenze di [Node](https://nodejs.org/)
```
$ npm install
```
5. Assicurarsi di aver installato [Grunt](https://gruntjs.com/)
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
