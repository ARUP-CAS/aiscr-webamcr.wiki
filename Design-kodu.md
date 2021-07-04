# Testy:

* Testy jsou soucasti CI.
* Klicovy soubor pro testy je core/tests/runner.py kde se vkladaji testove data do testovaci databaze (ktere pak testy manipuluji)
* Ikdyz se django migrace neuplatnuji pri nasazeni aplikace, pro spravnou funkci testu musi byt soucasti repozitare (CI skript je pouziva na vytvoreni testovaci databaze)

# Kod:

## Aplikace je strukturovana do nasledujicich apps:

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