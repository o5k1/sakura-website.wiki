## Premessa
Il sito internet (accessibile dalle reti studenti.math) è [tecnologie-web.studenti.math.unipd.it/tecweb/~ebicego/](http://www.tecnologie-web.studenti.math.unipd.it/tecweb/~ebicego/)

** attualmente il server non è aggiornato **

Per copiare i file collegarsi in ssh da terminale o tramite interfaccia grafica.


# Modifiche necessarie
Di seguito le modifiche necessarie affinché nel server tutto funzioni come in locale.

### HTML
* Correggere link 'a' in ogni pagina html, i riferimento a menu.cgi e login.cgi in ogni pagina html vanno cambiati con **cgi-bin/menu.cgi** e **cgi-bin/login.cgi**;

### CGI
* I file .cgi devono avere i permessi 755. Per farlo verificare con ls -l in cgi-bin che tutto abbia i permessi 'rwxr-xr-x' (anche le directory) altrimenti usare il comando chmod 755 *  (anche ricorsivo);
* Aggiornare il preambolo Perl in **#!/usr/bin/perl**;
* Il file login.cgi deve indirizzare index.html con **../index.html**;
* Il file login.cgi deve leggere il file admins.xml con questo path: **../data/admins.xml**;

### PM
* Tutti i file .pm in My/ NON so se devono avere i permessi. Per sicurezza io li ho messi;
* In My/Base.pm nella subroutines 'filename' il link al file menu.xml è da sostituire con il seguente: **../data/menu.xml**;
* In My/Base.pm nella sub 'printHeadHtml' gli href di style e script vanno cambiati rispettivamente con: **../css/style.css** e **../js/script.js** anche quello della shorticon in **../images/favicon.png**;
* In My/Base.pm nella sub 'checkSession' gli href vanno modificatiin **../accesso-negato.html** in entrambe le occorrenze;
* IN My/Base.pm nella sub printStartHtmlPublic l'href di 'fixed info' va sostituito con **../dove-siamo.html**;
