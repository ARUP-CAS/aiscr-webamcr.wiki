# Testy:

* Testy jsou soucasti CI.
* Klicovy soubor pro testy je core/tests/runner.py kde se vkladaji testove data do testovaci databaze (ktere pak testy manipuluji)
* Ikdyz se django migrace neuplatnuji pri nasazeni aplikace, pro spravnou funkci testu musi byt soucasti repozitare (CI skript je pouziva na vytvoreni testovaci databaze)

# Kod:

# Django Framework

Webová aplikace aiscr-webamcr je založena na frameworku Django.

## Architektura Django
Webova aplikace využívá síťovou architekturu klient-server.
![Architektura](https://djangobook.com/wp-content/uploads/mtv_drawing2_new.png)

Ze schematu je videt, ze django aplikace je založené na upravené MVC softwarové architektuře, kde 
1. Django Templates - poskytují system šablon pro vizualizaci
1. View Logic - reprezentuje nahledy (v klasickem MVC odpovidajici kontroleru) na straně serveru
1. App Logic - reprezentuje zbytek aplikační logiky
1. Models - reprezentují nástroje pro přístup k datům
1. Database - reprezentuje datové sady včetně databazového systemu, v kterém jsou data uložena (v našem případě Postgresql)



# Django Projekt

Django webová aplikace je strukturováná jako Django Projekt. Django Projekt se skládá z jedné či více Django applikacích (apps).
![](https://djangobook.com/wp-content/uploads/structure_drawing1_new.png)

# Django Applikace
Django Applikace je python package (balíček), který se stará o specifickou funkcionalitu webové aplikace.

## Webová aplikace/Django projekt aiscr-webamcr je strukturovan do nasledujicich apps:

1. core - spolecna funkcionalita pro vsechny casti
1. ez - externi zdroj
1. historie 
1. oznameni - pouze views souvisejici s oznameni
1. projekt
1. heslar - spoledna funkcionalita heslaru
1. uzivatel - osoby, uzivatele a organizace
1. pian
1. arch_z - akce a lokality
1. dokument
1. nalez
1. adb
1. neidentakce
1. pas - samostatne nalezy a spoluprace
1. komponenta
1. dj - dokumentacni jednotka