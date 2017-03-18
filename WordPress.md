# WordPress

> WordPress is web software you can use to create a beautiful website, blog, or
> app. We like to say that WordPress is both free and priceless at the same
> time.
>
> — From the WordPress website

## Installazione

Una volta che si è configurato un server web (con PHP) e un database (MySQL),
basta scaricare lo zip di WordPress dal [sito
ufficiale](https://wordpress.org/download/); decomprimerlo in una cartella del
server web puntare il browser verso quella cartella. Il famoso "5-minutes
installer" di WordPress dovrebbe avviarsi e basta seguire le indicazioni per
avere WordPress installato.

Su ambienti UNIX potrebbe essere necessario settare i permessi `644` alla
radice di WordPress in maniera ricorsiva

```sh
# chmod 644 path/to/wordpress -R
```

## Configurazione

Se si usa l'installazione di WordPress solo per sviluppo, si consiglia
caldamente di aprire il file `wp-config.php` (nella root di WordPress) e
settare la costante `WP_DEBUG` a `true`.
