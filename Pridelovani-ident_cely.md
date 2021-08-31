Kazdy zaznam ma prideleny ident_cely na zaklade svojej logiky.
# Projekt
## Docasny ident
* Prideluje sa pre projekty vytvorene v ramci oznameni
* Logika slozeni je: "X-" + region (M alebo C) + "-" + 9 mistne cislo (id z tabulky projekty doplnene na 9 cisel nulami)
* Priklad: "X-M-000001234"
* Kod: `webclient/core/ident_cely.py/get_temporary_project_ident`
## Permanentny ident
* Prideluje sa pre projekty vytvorene prihlasenymi uzivateli AMCR a pri archivaci projektu (ak projekt uz nema permanentny ident)
* Logika slozeni je: region (M alebo C) + "-" + rok + "-" + cislo sekvence z tabulky 'projekt_sekvence' doplnene na 5 cisel nulami
* Priklad: "M-2021-00034"
* Pri prekroceni maxima cisla sekvence (99999) se vrati uzivateli na web chybova hlaska
* Kod: `webclient/projekt/models.py/set_permanent_ident_cely`
# Projekt akcia
* Prideluje sa pre projektove archeologicke zaznamy
* Logika slozeni je: ident_cely projektu + pismeno abecedy v postupnosti od A po Z
* Priklad: "M-2021-00034A"
* Pri prekroceni maxima akcii u projektu (26) sa zobrazi chybova hlaska na webe
* Kod: `webclient/core/ident_cely.py/get_project_event_ident`
# Dokument
## Docasny ident
* Prideluje sa pre vytvorene dokumenty a 3D modely
* Logika slozeni je: "X-" + region (M alebo C) + "-" + rada (TX/DD/3D) + "-" + rok + "-" + 5 mistne cislo (nejvyssi cislo pro region, radu a rok z dokumentu)
* Priklad: "X-M-TX-2021-00034"
* Pri prekroceni maxima dokumentov pre dany region,radu a tok (99999) sa zobrazi chybova hlaska na webe
* Kod: `webclient/core/ident_cely.py/get_temp_dokument_ident`
## Permanentny ident
* Prideluje sa pre dokumenty pri archivaci
* Logika slozeni je: rada (TX/DD/3D) + "-" + rok + "-" + cislo sekvence z tabulky 'dokument_sekvence' doplnene na 5 cisel nulami
* Priklad: "DD-2021-00034"
* Pri prekroceni maxima cisla sekvence (99999) se vrati uzivateli na web chybova hlaska
* Kod: `webclient/dokumenty/models.py/set_permanent_ident_cely`