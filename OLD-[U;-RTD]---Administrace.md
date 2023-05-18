* Administrace se nacházi na url /admin.
* Obsahuje 8 položek:
1. Skupiny
2. Heslar
3. Historie vazby
4. Historie
5. Oznamovatele
6. Users
7. Rosetta (Tralsations)
8. Odstavky systemu

## Skupiny
- Obsahují hlavní role, které múžou být přirazeny uživately

## Heslar
- obsahují data z DB tabulky `heslar`
- list sa zobrazuje jako seznam tvořen sloupcem `heslo`
- každý záznam je možné upravit/smazat. Nebo je možné přidat nový záznam

## Historie vazby
- obsahují data z DB tabulky `historie_vazby`
- list sa zobrazuje jako seznam tvořen sloupcem `id` a v závorce `typ_vazby`
- každý záznam je možné upravit/smazat. Nebo je možné přidat nový záznam

## Historie
- obsahují data z DB tabulky `historie`
- list sa zobrazuje jako seznam tvořen sloupcemi `uzivatel` (FK do tabulky Users), `datum_zmeny`, `typ_zmeny`, `poznamka`, `vazba` (FK do tabulky historie_vazby)
- každý záznam je možné upravit/smazat. Nebo je možné přidat nový záznam

## Oznamovatele
- obsahují data z DB tabulky `oznamovatel`
- list sa zobrazuje jako seznam tvořen sloupcemi `email`, `adresa`, `odpovedna_osoba`, `oznamovatel`, `telefon`
- každý záznam je možné upravit/smazat. Nebo je možné přidat nový záznam

## Users
- obsahují data z DB tabulky `auth_user`
- list sa zobrazuje jako seznam tvořen sloupci `email`, `is_staff`, `is_active`, `organizace`, `ident_cely`
- na listu je možné filtrovat podle `is_staff`, `is_active`, `organizace`
- záznamy jsou seřazeny podle pole `email`
- je možné vyhledávaní fulltext v poli `email`
- každý záznam je možné upravit/smazat. Nebo je možné přidat nový záznam
- hodnota `is_staff` určuje, zda má uživatel přístup do administrátorského rozhraní
- hodnota `is_active` se změní na `True` poté, co proběhne potvrzení e-mailové adresy

## Rosetta (Translations)
- obsahuje preklik do části aplikace kde je možné delat překlady aplikace
- část aplikace obsahuje 1 soubor pro každý jazyk aplikace
- po kliknutí na soubor jazyku se zobrazí editovací tabulka v který je možné editovat preklad
- po uložení prekladu se automaticky pregenurujou soubory pro překlad, které používa aplikace

## Odstavky systemu
- obsahuji planovane a historicke odstavky systemu
- zaznam obsahuje:
    - od kdy se ma zobrazovat informativni hlaska na portalu
    - na kdy je odstavka planovana (hodinu pred ni se zakaze prihlasovani(text je nastavovan v Translations) a zacne uzivatele automaticky odhlasovat)
    - status jestli je odstavka aktivni/neaktivni
    - en a cs texty pro zobrazeni prihlasenemu uzivateli
    - en a cs texty v pripade odstavky pro login page a pro oznameni samostatne

## Generování oprávnění

Generování oprávnění je potřeba provést následujícími příkazy:

- ` python3 manage.py update_permissions --apps auth `
- ` python3 manage.py update_permissions --apps dokument `
- ` python3 manage.py update_permissions --apps heslar `
- ` python3 manage.py update_permissions --apps uzivatel `