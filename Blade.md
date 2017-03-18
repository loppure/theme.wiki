> The template engine.

Blade è un [template engine](https://github.com/loppure/theme/wiki/Template-Engine) per PHP usato dal framework
[Laravel](https://laravel.com/).

## Stato all'interno di Theine

È già incluso sia in Theine 1 (è l'unico template engine disponibile) che in
Theine 2 (dove però c'è scelta tra
[Twig](https://github.com/loppure/theme/wiki/Twig) e PHP *quasi* puro)

Comunque **non è assolutamente garantito** che rimanga pre-cariato nelle future
versioni i Theine 2. Non c'è nessuna intenzione di abbandonarlo, in special
modo per *L'oppure*, ma vorrei cercare di rendere Theine 2 un framework
*template engine agnostic*.

Nel caso che Theine 2 diventi *template engine agnostic* sarà comunque reso
possibile un'installazione il più veloce e indolore possibile.

## Installazione

Come già detto, in Theine 1 e 2 è già (per il momento) pre-caricato.

Purtroppo Blade non è disponibile "ufficialmente" come libreria standalone. Ci
si deve affidare a repository gestiti dalla community che si occupano di
renderlo disponibile al di fuori di Laravel.

Per installare la stessa versione di Blade che stiamo usando in Theine:
```sh
$ composer require spatie/laravel-blade
```

## Configurazione e utilizzo

Questa sezione è presente solo nel caso si desideri provare Blade fuori da
Theine/Laravel. Theine 1 implementa le funzionalità qui descritte nel
componente `Theine\View\View`, mentre Theine 2 implementa Blade come service
che viene inizializzato dal controller.

L'esempio di codice è preso dal repository su github:

```php
<?php

/*
|--------------------------------------------------------------------------
| Register The Auto Loader
|--------------------------------------------------------------------------
|
| Composer provides a convenient, automatically generated class loader
| for our application. We just need to utilize it! We'll require it
| into the script here so that we do not have to worry about the
| loading of any our classes "manually". Feels great to relax.
|
*/

require 'vendor/autoload.php';

use Spatie\Blade\Blade;

$views = __DIR__ . '/views';
$cache = __DIR__ . '/cache';

$blade = new Blade($views, $cache);
echo $blade->view()->make('hello');
```

L'esempio di codice appena riportato renderizzerà il file `views/hello.blade.php`.

Si possono anche passare delle variabili ai template:
```php
// ...

$data = [ 'foo' => $baz, 'bar' => bar(2) ];

echo $blade->view()->make('hello', $data);
```

Quest'ultimo esempio di codice renderizzerà sempre il file
`views/hello.blade.php` e renderà disponibile nel template le variabili `$foo`
e `$bar`.

## I template

I template Blade sono dei semplici file html dove sono disponibili dei comandi
aggiuntivi.

### Definizione di un layout

Dato che la maggior parte delle applicazioni web usa lo stesso template per
molte pagine, è comodo averlo definito una volta sola in un unico file. Si
supponga che questo sia il file `views/layout.blade.php`

```html
<!doctype html>
<html>
    <head>
        <title>App name - @yield("title")</title>
    </head>
    <body>
        @section("sidebar")
            <section>
                <p>This is the main sidebar</p>
            </section>
        @show

        <div class="container">
            @yield("contaier")
        </div>
    </body>
</html>
```

Non c'è nulla di straordinario in questo file, se non un classicissimo markup
html di base. E le direttive di Blade.

La direttiva `@section`, come suggerisce il nome, definisce una sezione, mentre
`@yield` "stampa" il contenuto di una certa sezione.

Proviamo ora a scrivere il template `home.blade.php`
```html
@extends('layout')

@section('title', 'Home page')

@section('sidebar')
    @parent
    <p>Questo contenuto verrà aggiunto nella sidebar principale</p>
@endsection

@section('content')
    <p>Questo è il contenuto della pagina</p>
@endsection
```

Esaminiamo il tutto riga per riga.

1. `@extends` indica che si vuole estendere un template. Quando si indica il
   nome di un template (in blade), si omette l'estensione del file
   (`.blade.php`) e, se il file si trova in altre directory, si usa il `.` come
   directory separator.

    Esempio: `@extends('layouts.master')` estende il file `views/layouts/master.blade.php`

2. `@section('title')` definisce una sezione di nome `title` avente come contenuto "Home page".

    Se, nel template che si estende, è stato definito un
    `@yield('section_name')`, il contenuto della sezione `section_name` andrà
    stampato in quel punto. In questo modo, nell'esempio presentato, settiamo
    il titolo della pagina nel `layout` da un template esterno.

3. `@parent` stampa il contenuto originario di quella sezione.

    Non sempre vogliamo azzerare completamente il contenuto di una sezione e
    sovrascriverla quando estendiamo un template. Potremmo, ad esempio, solo
    voler aggiungere dei contenuti prima o dopo il contenuto originario.
    `@parent` ci permette di fare proprio questo!

    Immaginiamo di aver definito una sezione `javascripts` dove mettere tutti
    gli script. Nel layout quella sezione conterrà degli script generici,
    mentre in alcune pagine vorremmo solo aggiungere degli script *ad-hoc*
    lasciando quelli generici al loro posto.

3. `@section('content')` l'ultima sezione definita non ha nulla di
   particolarmente interessante.

### Variabili

Ovviamente è possibile stampare le variabili passate da PHP a Blade. Per farlo,
basta mettere il nome della variabile all'interno di di due parentesi graffe.
Un esempio:

```blade
Hello, {{ $name }}
```

Non si è limitati a stampare solo i dati passati alla view. Si può stampare il
risultato di una qualunque funzione PHP:
```blade
L'attuale timestamp UNIX è {{ time() }}.
```

**NB** Tutto ciò che viene passato all'interno di `{{ ... }}` viene filtrato con la
[funzione `htmlentities`](http://php.net/manual/en/function.htmlentities.php).
Si può stampare direttamente il contenuto di quella sezione usando la notazione

```blade
{!! $name !!}
```
anche se è una pratica vivamente sconsigliata in quanto rende vulnerabili ad
attacchi [XSS](https://it.wikipedia.org/wiki/Cross-site_scripting) (cross-site
scripting).

### Controllo del flusso

Che linguaggio di templating è uno che non supporta delle strutture di
controllo del flusso?

In blade ne abbiamo diverse:

 * `@if`

        @if(count($records) == 1)
            I have one record!
        @elseif(count($records) > 1)
            I have multiple records!
        @else
            I don't have records
        @endif

    `@if` e `@endif` sono obbligatori, `@else` e `@elseif` si possono mettere
    se c'è necessità. Ovviamente ci possono essere diversi `@elseif` ma un
    unico `@else`.

 * `@unless`

        @unless($logged_in)
            You are not logged in.
        @endunless

    `@unless` è un `@if` negato che non accetta `@else` o `@elseif`. Serve
    sostanzialmente per rendere più leggibili i template. Lo stesso template
    senza `@unless` sarebbe stato:

        @if(!$logged_in)
            You are not logged in.
        @endif

E anche i loop:

 * `@for`

        @for ($i = 0; $i < 10; $i++)
            {{ $i }}
        @endfor

 * `@foreach`

        @foreach ($categories as $category)
            {{ $category }}
        @endforeach

 * `@forelse` sostanzialmente uguale a `@foreach`, ma con la possibilità di
    stampare del testo di default

        @forelse ($tags as $tag)
            {{ $tag }}
        @empty
            Nessun tag
        @endforelse

 * `@while`

        @while (true)
            Non puoi fermarmi!
        @endwhile

### Sub views

Per comodità, alcuni *snippets* html possono essere messi in file separati, e
richiamati quando ve ne è bisogno, usando la direttiva `@include`

```html
<div>
    @include('shared.errors')

    <form>
        <!-- ... -->
    </form>
</div>
```

Tutte le variabili saranno disponibili anche al file incluso, anche se è
possibile passarne di extra:

```blade
@include('foo.bar', ['baz' => 'foobar'])
```

### Commenti

HTML permette avere dei commenti, commenti che però vengono serviti al browser.
Blade fornisce una notazione per i commenti che, invece, non rimangono
nell'HTML che viene servito.

```
{{-- Questo commento non sarà presente nell'HTML --}}
```
