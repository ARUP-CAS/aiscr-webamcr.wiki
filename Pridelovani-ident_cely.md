Kazdy zaznam ma prideleny ident_cely na zaklade svojej logiky.
# Projekt
## Docasny ident
* Prideluje sa pre projekty vytvorene v ramci oznameni
* Logika slozeni je "X-" + region (M alebo C) + 9 mistne cislo (id z tabulky projekty doplnene na 9 cisel nulami)
* Priklad: "X-M-000001234"
* `webclient/core/ident_cely.py/get_temporary_project_ident`