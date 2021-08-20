# Testy:

* Testy jsou soucasti CI.
* Klicovy soubor pro testy je core/tests/runner.py kde se vkladaji testove data do testovaci databaze (ktere pak testy manipuluji)
* Ikdyz se django migrace neuplatnuji pri nasazeni aplikace, pro spravnou funkci testu musi byt soucasti repozitare (CI skript je pouziva na vytvoreni testovaci databaze)

# Kod:

# Django Framework

Webová aplikace aiscr-webamcr je založena na frameworku Django.

## Architektura Django
Webová aplikace v Djangu využívá síťovou architekturu klient-server.

![Architektura](https://djangobook.com/wp-content/uploads/mtv_drawing1_new.png)

![](https://djangobook.com/wp-content/uploads/MTV-Diagram.png)

Ze schematu je vidět, že Django aplikace je založená na softwarové architektuře Model-View-Template, kde
* Template - reprezentuje vizualizaci.
* View - náhledy (v klasickem MVC odpovidajici kontroleru)
* Model - umožňuje přístup k datům a operace nad daty

* Database - reprezentuje datové sady včetně databazového systemu, v kterém jsou data uložena (v našem případě Postgresql)



# Django Projekt

Django webová aplikace je strukturováná jako Django Projekt. Django Projekt se skládá z jedné či více Django applikacích (apps).
![](https://djangobook.com/wp-content/uploads/structure_drawing1_new.png)

# Django Applikace
Django Applikace je python package (balíček), který se stará o specifickou funkcionalitu webové aplikace.

Složka balíčku reprezentující Django aplikace ma následující strukturu:
* migrations/ - složka obsahující migrace/změny v databázi
* tests/ - složka obsahující skripty s testy
* \_\_init\_\_.py - soubor označující složku tvořící python balíček
* admin.py - modul kde jsou registrovany modely používané Django aplikací.
* apps.py - modul obsahující konfigurační třídu nazvanou podle Django aplikace (obodobny pro všechny třídy)
* models.py - modul obsahující modely používané aplikací
* tests.py - modul obsahující procedury spouštěné během testování aplikace
* views.py - modul obsahující náhledy (view) pro aplikaci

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

## Struktura app

Django Aplikace je package 
