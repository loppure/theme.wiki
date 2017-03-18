## Un po' di storia del progetto

Nei suoi primi momenti di vita l'oppure (l'allora **oppure pordenone**)
girava con temi acquistati.

Si sentiva però l'esigenza di aggiungere funzionalità e rendere il più
scalabile possibile il codice per ampliarlo in futuro.

Nacque così, con non poche difficoltà, una prima versione del tema.
Quella prima versione, a causa di una certa ignoranza in ambito PHP ma soprattutto
a causa dell'organizzazione interna di WordPress, fu un fallimento.

Il tema funzionava, ma non basta etichettare un progetto come
*Just Works™* per poterne andare fieri.

Le principali problematiche erano due: l'incredibile disordine interno e la
difficoltà che si avrebbe avuto nell'ampliarlo a causa del caos nel codice.

Iniziammo così lo sviluppo di una seconda versione del tema. Questa volta le cose andarono meglio. Avevamo iniziato a sfruttare strumenti
potenti per il frontend come [Grunt](https://github.com/loppure/theme/wiki/Grunt), [SASS](https://github.com/loppure/theme/wiki/Sass) e
[CoffeeScript](https://github.com/loppure/theme/wiki/Coffeescript).

Il frontend iniziava quindi a prendere forma e ad assomigliare di più a un progetto professionale,
il backend però si rivelava ancora un problema: non sembrava assolutamente un progetto
PHP professionale.

C'erano pezzi di codice sparsi su vari file, alcune cose erano implementate a
oggetti mentre altre a funzioni... Un disordine non tollerabile. Diventava
difficile poter sviluppare nuove funzioni sopra un tema organizzato così!

Mentre cercavamo una soluzione io ho iniziato a lavorare con un framework PHP,
[Symfony](https://symfony.com). Rimasi stupito dalla bellezza dell'organizzazione del codice in quel progetto. Si tratta di un framework professionale
creato dall'unione di diverse componenti (librerie), completamente
Object-Oriented, testato e strutturato per poter essere ampliabile

Ispirato da Symfony ho iniziato i lavori su **Theine**!

Theine è stato uno *starter theme* totalmente orientato agli oggetti.

Fornisce una buona *separation of concerns*. Per semplificare ancora di più il
lavoro ho deciso di sfruttare un [Template Engine](https://github.com/loppure/theme/wiki/Template_engine),
[Blade](https://github.com/loppure/theme/wiki/Blade) <sup>[1](#n1)</sup>.

Theine, comunque, aveva ancora un *piccolo* problema: mancava un [DI](https://en.wikipedia.org/wiki/Dependency_injection) e
una configurazione centralizzata. Gli oggetti venivano inizializzati quando
servivano e non vi era modo (senza modificare il codice) di usare altre classi.
*In realtà, solo per quanto riguarda la classe `controller` e `view` ciò è
possibile. La classe `router` inzializza qualunque classe gli venga passata
come parametro per una certa route, quindi è possibile usare dei controller che
non estendano `Theine\Controller\Controller` e che si occupino di
implementare delle view*.

Per questo motivo, ho iniziato una riorganizzazione del codice presente, per
poter dare alla luce **Theine 2**.

Theine 2 è ancora lungi dall'essere finito. Al momento della stesura di questo
documento (luglio 2016) il progetto ha preso forma, ma mancano ancora diverse
cose (in primis ampliare il Dependency Injector).

Questa wiki coprirà sia Theine che Theine 2.

## Note

  * <b id="n1">1</b> [Official documentation for Blade](https://laravel.com/docs/5.2/blade)
