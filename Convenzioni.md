# Convenzioni

> Avoid conventions that demonstrate a lack of competence.

Le convenzioni usate nella wiki sono tutte elencate qui. Si consiglia pertanto
di leggerle e tenerle a mente mentre si consulta la wiki.

## Riga di comando

Quando viene presentato un comando da eseguire, si userà questa forma per
indicare che il comando va eseguito con i privilegi di utente normale

```sh
$ commmand arg1 arg2
```
oppure questa forma per indicare che va eseguito con i privilegi di
amministratore:
```sh
# command agr1 arg2
```

Ovviamente comandi indicati per essere eseguiti con i privilegi di root
possono, se non esplicitato, essere impartiti anche da utente normale con
l'ausilio del [comando `sudo`][1].

## Indentazione e stile del codice

Nonostante in Theine 1 in alcuni punti siano stati usati i tab per indentare il
testo, nello sviluppo si **devono** usare 4 spazi. Questo va applicato sia per
JavaScript che per PHP.

### Esempio di stile di PHP

```php
<?php
namespace Foo\Bar;

use BarInterface;
use Bar\AbstractBar;
use OtherVendor\Bar\FooBar;

class Xyz extends AbstractBar implements BarInterface
{
    public function sampleFunction($a, $b=null)
    {
        if ($a == $b) {
            bar();
        } else {
            FooBar::bar($a, $b);
        }
    }

    final public static function bar()
    {
        // method body...
    }
}
```

Per approfondire [consultare php-fig *coding
style*](http://www.php-fig.org/psr/psr-2/).

### Esempio di stile di JavaScript

Come stile di stesura del codice JavaScript mi sento di consigliare il
seguente:

```javascript
/**
 * Per rendere quelle funzioni "nascoste" al resto della pagina (la privacy è
 * importante!) basta usare una closure
 */
(function () {
    var results = [ /* ... */ ];

    document.querySelector('#search')
        .addEventListener('keyup', function (e) {
            if (e.keyCode === 13) {
                var page = this.value();

                // cerca la pagina desiderata tra i risultati e sceglie il
                // primo risultato
                var entry = results.filter(function (i) {
                    return i[0].toLowerCase() === page.toLowerCase();
                })[0];

                window.location.href = '/docs/'+ entry[1];
            } else {
                // non hai battuto invio D:
            }
        });

    function renderResults(array) {
        $("#results").html("");
        array.forEach(function (item) {
            var e = $('<option value="' + item[0] + '"></option>');
            $("#results").append(e);
        });
    }

})();

```

Per approfondire [JavaScript Crockford *coding
style*](http://javascript.crockford.com/code.html).

## Markdown

Il testo di questa wiki, liberamente modificabile, è scritto in markdown. Una
breve referenza sul markdown è reperibile
[qui](https://gist.github.com/clintel/1155906).

[1]: https://wiki.archlinux.org/index.php/Sudo_(Italiano)
