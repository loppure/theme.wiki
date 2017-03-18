# Git

> I've met people who thought that git is a front-end to GitHub. They were
> wrong, git is a front-end to AUR.
>
> — Linus Torvalds

Git è un VCS, *version control system* largamente usato da svariati progetti
open source.

La pagina della wiki qui presente copre un utilizzo *generale* di git, non
focalizzato strettamente sull'utilizzo nello sviluppo del tema (è generica
abbastanza da coprire un utilizzo "normale" su progetti molto diversi tra loro)
ma nemmeno troppo specifico da risultare tedioso.

Dato che copre molti aspetti di git, si sconsiglia di affrontarla tutta in un
colpo unico, ma di prendersi del tempo e fare qualche prova (oltre a quelle
proposte).

Si fa notare anche che nel corso di questa pagina della wiki si userà git da
linea di comando, se si preferisce un'interfaccia grafica si consulti il
paragrafo [Git GUI](#git-gui).

![In case of fire](img/in-case-of-fire.jpg)

## Installazione

Git è disponibile per GNU/Linux, *BSD, OSX e windows.

Su Arch Linux:
```sh
$ sudo pacman -S git
```

Su Debian/Ubuntu:
```sh
$ sudo apt-get install git-all
```

Su Fedora/CentOS/RedHat:
```sh
# dnf install git-all # oppure yum install
```

Su sistemi OSX (recenti) si può installare git attraverso XCode, oppure dal [sito
ufficiale](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

Su Windows si può installare git attraverso il [sito
ufficiale](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git),
oppure attraverso Cygwin.

È inoltre possibile anche scaricare i sorgenti sempre dal [sito
ufficiale](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

## Configurazione

Per poter usare git, bisogna settare almeno il proprio nome e un'email:

```sh
$ git config --global user.name  "John Doe"
```

```sh
$ git config --global user.email "johndoe@foobar.com"
```

Se si desidera ottenere un output colorato (opzionale)
```sh
$ git config color.ui true
```

## Concetti principali

![Git joke](img/git-joke.png)

*(Ovviamente la vignetta è satirica, si sconsiglia vivamente di cancellare e
riscare un repo)*

Un VCS è sostanzialmente un programma che tiene traccia dei cambiamenti a un
gruppo di file nel tempo.

L'insieme di file che un VCS controlla viene chiamato *repository*.

L'idea principale dietro a un VCS è quella di poter tornare indietro nel tempo
a versioni precedenti di un dato file nel caso lo si voglia.

Un sistema di controllo distribuito (*distributed VCS*), come git, permette
inoltre a più sistemi di hostare un'intera copia di un repository e ciò
permette agli utenti di quei sistemi di collaborare sui cambiamenti al
repository.

### I commit

Fare un commit significa registrare un cambiamento effettuato al progetto. Per
poter fare un commit bisogna aver configurato il nome e l'email sul client git
che stiamo usando, altrimenti git ci chiederà di provvedere nome e indirizzo
email. Si consulti la [Configurazione di git](#configurazione) per settare
queste informazioni.

### Le Branch

Generalmente le branch vengono definite "una linea di sviluppo" sebbene sia più
corretto definirle "un grafo aciclico di sviluppo" piuttosto che una linea.

Una branch non è altro che un nome per un commit particolare e tutti i suoi
predecessori. Ad esempio:

```
A----C----E   ("stabile")
 \
  B----D----F  ("nuova-idea")
```

I commit `A`, `C` ed `E` si trovano nella branch `stabile` mentre, per
definizione, `A`, `B`, `D` ed `F` sono nella branch `nuova-idea`.

Più avanti vedremo come unire branch e poter fare dei rollback.

Senza addentarci troppo nei dettagli, possiamo fare una suddivisione nei tipi
di branch:

 - branch *locali*

     Come suggerisce il termine sono branch, per l'appunto, locali

 - *remote-tracking* branch

     Di sicuro le più interessanti. Sono delle branch su server esterni, che
     però vengono tracciate in locale.

## Creare un repository

Abbiamo già definito che un repository è un insieme di file. Git usa una
cartella come radice del progetto e identifica tutti i file e le sottocartelle
presenti in essa come appartenenti al repository.

Se si desidera creare un repository, basta aprire (o creare) una cartella e poi
eseguire all'interno della cartella

```sh
$ git init
```

Semplice, no?

## Clonare un repository

Ho menzionato il fatto che git si è sviluppato attorno al concetto di permettere
a più utenti di lavorare insieme. Le basi di questa collaborazione giacciono
sul concetto di *clonare* repository.

Quando si clona un repository si sta scaricando una copia del progetto.

Clonare un repository è semplice: basta usare il comando `git clone` seguito un
URL. Ad esempio, per clonare il repository con i miei *dotfiles*:

```sh
$ git clone https://github.com/omar-polo/dotfiles.git
```

Un paio di cose importanti da far notare a questo punto:

1. Non associare `git` e *github*! *Github* fornisce un servizio di hosting, ma
   si possono tranquillamente usare altri servizi (Bitbucket), o altri server
   (anche "*caserecci*").
2. Nell'esempio presentato usa il protocollo HTTPS, ma sono supportati anche
   altri protocolli (SSH e un protocollo git omonimo)
3. Quando si clona un repository per la prima volta in un progetto git si
   chiama quel server `origin`. D'ora in poi faremmo riferimento ai server
   online con il termine `origin`, anche se è possibile chiamarli diversamente

Quando si clona un repository, oltre al codice si ottiene anche una sorta di
link al progetto remoto. È possibile vedere la lista dei repository remoti
eseguendo
```sh
$ git remote -v
```
nella directory di un progetto. L'output dovrebbe essere qualcosa del genere:
```sh
origin  git@github.com:omar-polo/dotfiles.git (fetch)
origin  git@github.com:omar-polo/dotfiles.git (push)
```

Anche se ogni repository git (clone o meno che sia) è completamente
indipendente dagli altri, questa referenza a un repository remoto permette di
collaborare con altre persone sullo stesso progetto.

## Workflow

Prima di dilungarci sul workflow di un repository git, ecco un'immagine
riassuntiva di *quasi* tutte le azioni che si possono fare. Piccola nota:
l'immagine chiama *local repository* quello che noi abbiamo definito HEAD.

![git workflow](img/git-comands-and-model.png)

La copia locale (*clone*) del repository è formata da 3 "alberi" mantenuti da
git.

 - il primo è la **directory di lavoro** che contiene i file attuali: è
scritta direttamente nel filesystem;
 - il secondo è l'**index** che fa da spazio di transito per i file
 - l'ultimo è l'**HEAD** che punta all'ultimo commit.

Entriamo nel dettaglio con un esempio pratico.

### Gestione di un repo *fake*

Creiamo una cartella e inizializziamo all'interno un repository git con
```sh
$ mkdir test-git
$ cd test-git
$ git init
```

Dall'ultimo comando dovremmo ottenere un output simile a `Inizializzato un
repository Git in /tmp/test-git/.git/`.

*Nota*: se si sta usando un prompt DOS i comandi potrebbero essere leggermente
diversi. `mkdir` dovrebbe funzionare lo stesso, mentre per entrare nella
directory potrebbe essere necessario usare un altro comando (`help` potrebbe
aiutare). Se si usa la `git bash` sotto Windows (o cygwin) non ci sono problemi.

Eseguiamo quindi ` git status` per conoscere lo stato attuale del repository.

Dato che è stato appena creato non dovremmo stupirci di ottenere come risposta
```sh
$ git status
Sul branch master

Commit iniziale

nothing to commit (create/copy files and use "git add" to track)
```

Creiamo quindi un file `index.html` con il seguente contenuto:
```html
<!doctype html>
<html>
    <head>
        <title>Homepage</title>
    </head>
    <body>
        <h1>Il mio bellissimo sito web!</h1>
    </body>
</html>
```
e ricontrolliamo lo stato del repo

```sh
$ git status
Sul branch master

Commit iniziale

Untracked files:
  (use "git add <file>..." to include in what will be committed)

          index.html

          nothing added to commit but untracked files present (use "git add" to track)
```

Git ci informa che è stato creato un nuovo file (`index.html`) e che non è
nella lista di file che lui traccia. Per far si che git si occupi di tracciare
i file dobbiamo dirgli di farlo.

Come?
```sh
$ git add index.html
```

Controllando di nuovo lo stato del repository git ci informerà che ci sono dei
cambiamenti a cui fare il commit (nello specifico l'aggiunta del file
`index.html`).

Facciamo dunque il commit del file:
```sh
$ git commit index.html -m "Creata la homepage"
[master (root-commit) 1e4f6a0] Creata la homepage
 1 file changed, 9 insertions(+)
  create mode 100644 index.html
```

È anche possibile usare solo `git commit index.html` per fare il commit. In tal
caso git lancerà un editor di testi (quello di default del sistema o quello
contenuto nella variabile di sistema `$VISUAL` o `$EDITOR` in ambienti UNIX)
con il quale potrete inserire il messaggio relativo al commit.

Se si intende fare un commit includendo più file contemporaneamente potrebbe essere scomodo dover
digitare `git commit file1 file2 ... fileN`. Git ha un'opzione (`-a`) che
permette di "selezionare" tutti i file modificati per quel commit. Se si usano
dei front-end grafici potrebbero esserci funzioni analoghe.

A questo punto `git status` dovrebbe informarci che è tutto a posto.

#### Gli alberi

Ora ricostruiamo come sono cambiate le informazioni contenute nei tre alberi
precedenti nel corso di questo esperimento.

La directory di lavoro è quella contenente i file che abbiamo creato (il
singolo file invero), pertanto non è successo nulla di particolare in questo
albero.

È molto più interessante quello che è successo all'**index** e all'**HEAD**!
L'index, fino a quando abbiamo lanciato `git add` era vuoto. `git add` ha
aggiunto quel file all'index e lo ha messo "in coda" per un commit. In questo
intervallo di tempo l'HEAD era vuoto, esattamente come quando abbiamo creato il
repo. Quando abbiamo fatto il commit deil file `index.html` abbiamo modificato
sia l'index che l'HEAD. L'index è tornato vuoto dato che non ci sono più file
modificati, mentre l'HEAD ora punta all'ultimo commit effettuato.

#### L'utilità dei tre alberi

Sebbene possa sembrare una complicazione l'introduzione di questi tre alberi vi
posso garantire che non lo è. Assolutamente.

Ecco un paio di esempi:

 - generalmente facciamo diverse modifiche mentre lavoriamo in un progetto, ma
     non è detto che tutte le modifiche fatte vadano raggruppate in un unico
     commit. L'index ci permette appunto di ottenere questo.

 - immaginiamo di aver fatto delle modifiche che vogliamo eliminare e
     ritornare all'ultimo commit effettuato (modifiche applicate per sbaglio o
     volute ma non riuscite o addirittura aggiunte di file che non dovevamo
     aggiungere) come possiamo fare? Ecco che entra in gioco l'**HEAD**!
     Possiamo dire a git di fare il reset allo stato in cui si trovava l'HEAD.
     Approfondiremo in futuro la possibilità di fare dei *rollback* per tornare
     a stati precedenti

## Caricare le modifiche locali

Abbiamo discusso di come clonare repo, fare modifiche e registrare le
modifiche, ma non abbiamo parlato ancora del *cuore* della collaborazione: la
condivisione delle modifiche locali.

In realtà, come quasi tutte le azioni che abbiamo discusso fin'ora, anche
caricare i commit locali è di una semplicità disarmante. Una volta registrati
`n` commit in locale, con il comando `git push origin --all` possiamo caricare
tutte le modifiche effettuate in locale. In base alla configurazione potrebbe
essere che git richieda l'inserimento di un username e/o password.

Nel caso in cui volessimo caricare solo le modifiche fatte in una specifica
branch: `git push origin <branch>`.

## Scaricare le modifiche remote

Anche l'operazione di scaricamento delle modifiche effettuate da altri è tutto
sommato semplice.

#### Il modo facile

```sh
$ git pull origin
```
Letteralmente «git! Scarica tutto quello che trovi di nuovo sul server
*origin*».

#### La cosa giusta da fare

Nonostante il metodo appena descritto sia facilissimo, esso si limiterà a
scaricare **tutto** quello che è stato caricato sul server, indipendentemente
dalla branch e senza notificarci prima cosa verrà cambiato.

Un approccio più intelligente è quello di usare `fetch` in combinata con
`merge`. Vediamo come!

`git fetch` si occupa di andare nel server remoto e controllare se è successo
qualcosa, ecco un esempio:

```sh
$ git fetch
remote: Counting objects: 59, done.
remote: Compressing objects: 100% (47/47), done.
remote: Total 59 (delta 29), reused 0 (delta 0)
Unpacking objects: 100% (59/59), done.
Da bitbucket.org:omar_polo/loppure
   ecb9996..78a83a6  js-intro   -> origin/js-intro
```

Ad essere sinceri l'output non è ricchissimo, ma ci da un'informazione
importante: la branch `js-intro` (quella in cui mi trovavo quando ho lanciato
`git fetch`) ha ricevuto dei commit che non ho scaricato. Per avere qualche
informazione si può lanciare `git status` che ci informerà che, nonostante la
"directory di lavoro è pulita" (un modo carino di dire che è tutto ok) ci sono
dei commit remoti che possono essere scaricati.

Più avanti, quando parleremo dell'history, vedremo come sarà possibile anche
controllare più ne dettaglio quei commit remoti prima di applicarli.

Ora entra in gioco merge. Merge serve per unire due branch. In questo caso
potremmo unire la branch locale (`js-intro`) con quella remota
(`origin/js-intro`).

```sh
$ git merge origin/js-intro
Aggiornamento di ecb9996..78a83a6
Fast-forward
 public/assets/src/sass/card/_card-desktop.scss              |   2 +-
 public/assets/src/sass/commenti/card/_commenti-desktop.scss |   6 ++--
 public/assets/src/sass/sistemare/_SISTEMAMI.scss            |  24 +++++----
 public/assets/src/script/Card/comments.js                   | 188 +++++++++-----
 public/assets/src/script/desktop.js                         |   5 ++-
 public/assets/src/script/wrapper_categories/categories.js   |  33 +++++++
 6 files changed, 163 insertions(+), 95 deletions(-)
 create mode 100644 public/assets/src/script/wrapper_categories/categories.js
```

Infatti git considera due branch *diverse* `js-intro` e `origin/js-intro`!
Questo aspetto permette una gestione più astratta dei repository: infatti anche
qualora volessimo unire due branch (locali o meno) useremo `git merge`. Git ci
evita di imparare a memoria un altro comando!

Approfondiremo in seguito la gestione delle branch, quindi per ora si ignori
questo aspetto, approfondiamo, invece, come git riesce a scaricare e applicare
le modifiche fatte da altri sui nostri file locali (quei `+` e `-` di prima,
insomma).

### Merge & Automerge

Git ha un meccanismo di unione (*merge*) dei commit effettuati: è questo che
permette a più persone di lavorare sullo stesso progetto (anche sullo stesso
file) senza bisogno di interventi manuali.

Purtroppo questo meccanismo non è perfetto! Ci possono essere alcuni casi un
cui git ci chiederà di fare il merge a mano. I casi in cui git potrebbe
rincorrere i queste problematiche sono due:

1. Nell'invio di `n` commit a un server
2. quando proviamo a unire (`merge`) due branch

Le motivazioni che possono portare a questo problema sono:

 - modifiche sulla stessa linea di un file
 - modifiche su file che sono stati cancellati

In quasi tutti gli altri casi git è capace di sistemare le cose da solo.

Nel caso che git si rifiuti di inviare dei commit o effettuare il merge per via
di errori nella fare di *automerging*, bisognerà fare le seguenti azioni:

1. Scaricare i commit online (nel caso in cui git si rifiuti di inviare i
   commit, non nel caso di unione di due branch)

2. `git status` ci informerà della presenza di conflitti e i file dove si
   trovano i conflitti. Un piccolo esempio:

           $ git status
           On branch branch-b
           You have unmerged paths.
             (fix conflicts and run "git commit")

           Unmerged paths:
             (use "git add ..." to mark resolution)

           both modified:      planets.md

           no changes added to commit (use "git add" and/or "git commit -a")

       In questo caso ci sono stati dei cambiamenti sulla stessa linea nel file
       `planets.md` e, nel provare a unire due branch contenti le modifiche, git
       non sa come comportarsi, quindi ci chiede di sistemare le cose

3. Risolvere i conflitti: aprendo il file con conflitti troveremo una
   situazione simile a quella rappresentata dove dovremmo scegliere una delle
   due versioni (oppure unirle) e poi rimuovere le linee contenenti `<<<<<`,
   `>>>>>` e `======`

            [ ... ]

            <<<<<<< HEAD
            [ modifiche effettuate da noi ]
            =======
            [ modifiche nell'altra branch ]
            >>>>>>> branch-a

            [ ... ]

4. Fare un commit

    Possiamo fare commit individuali per le singole modifiche ai file, oppure
    raggruppare il tutto in un unico commit, sta al buon senso decidere come
    agire a questo punto.

## History & rollback

Per consultare lo storico basta digitare `git log` che ci darà la lista degli
ultimo commit.

Se volessimo conoscere i cambiamenti degli ultimi `n` commit si può usare `git
diff HEAD^n` oppure, per escludere le modifiche locali non registrare `git diff
HEAD^n..` (ci sono due `.` immediatamente dopo il numero).

Si può anche controllare un commit nello specifico con `git diff <id-commit>`.

### Tornare indietro nel tempo

Una delle comodità più grandi di qualunque CVS che si rispetti è quella di
poter tornare indietro nel tempo, e git non fa eccezione. Per brevità tratterò
solo alcuni casi che reputo più frequenti.

1. Voler annullare tutti i cambiamente fatti a `n` (>= 1) file (resettare quel
   file allo stato nell'HEAD)

        $ git checkout -- <file(s)...>

2. Voler tornare indietro (con tutti i file ovviamente) a un certo commit:

    Per "un'occhiatina veloce" e poi tornare dove ci si trovava

        $ git checkout <commit-id>

    Per fare modifiche basta creare una branch da quel commit in poi

        $ git checkout -b <nome-nuova-branch> <commit-id>

3. Annullare completamente i cambiamenti locali e recuperare l'ultima versione
   dal server (si sostituisca `origin` e/o `master` con i nomi appropriati in
   caso)

        $ git fetch origin
        $ git reset --hard origin/master

### Tags

Nel caso che il codice venga rilasciato potrebbe essere comodo associare a uno
specifico commit un numero di versione, ad esempio `1.0.0`.

Git supporta questa funzionalità come anche il poter fare un rollback a uno
specifico tag (git chiama così i numeri di versione).

Per creare un tag

```sh
$ git tag <numero di versione> <commit-id>
```

```sh
$ git reset --hard <tagname>
```

## Git GUI

Esistono diversi programmi che offrono un'interfaccia grafica per fare tutto
ciò che ho descritto in questa pagina, oltre ad anche azioni più complesse.

Nel caso si fosse interessati c'è una lista [sito
ufficiale](https://git-scm.com/download/gui/linux).

## Link esterni

 - [«*git - la guida tascabile*»](http://rogerdudler.github.io/git-guide/index.it.html)
 - [«*My Git Workflow*»](http://blog.osteele.com/posts/2008/05/my-git-workflow/)
 - [«*Git: fetch and merge, don't pull*»](http://osteele.com/archives/2008/05/my-git-workflow)
 - [«*Resolving a merge conflict from the command line*»](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/)
 - [«*A Non-Programmer's Introduction to Git*»](http://blog.scottlowe.org/2015/01/14/non-programmer-git-intro/)
 - [«*Merging vs. Rebasing*»](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/)
