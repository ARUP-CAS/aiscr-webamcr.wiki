Oprávnění využívá model `Opravneni` a `KonkretniOpravneni` a umožňuje řídit přístup k pohledům a záznamům.

**Vlastník**
* akce či dokumentu (a jejích potomků) = uživatel, který zapsal záznam
* projektu = nepoužívá se

**Stejná organizace**
* u projektu a podřízených DT (vč. akcí a dokumentů; jinde se nepoužívá) = uživatel (archeolog) s totožnou organizací, jako je v poli projekt.organizace

V Modelu `Opravneni` se nastavuje adresa a role pro kterou se použije pak konkrétní opravnení:
* `role` - uživatelská role, pro kterou je oprávnění nastaveno.
* `adresa_v_aplikaci` - adresa v aplikaci v urls začínajíci s `/`, napríklad `/projekt/zrusit/<str:ident_cely>`.

V Modelu `KonkretniOpravneni` se nastavují konkrétní oprávnení která se mají pro adresu a roli skontrolovat:
* `druh opravneni` - nastavení úrovně oprávnění. Pole má následující možnosti:
    * `Nic` - přístup k pohledu není povolen.
    * `Vlastni` - přístup k vlastním záznamům.
    * `Organizace` - přístup k záznamům, které patří uživatelům ze stejné organizace.
    * `Vse` - přístup ke všem záznamům.
    * `Stav` - přístup k záznamům podle stavu. Pokud vybráno, pak povinné pole `porovnani stavu` a `stav`.
    * `Xid` - přístup jen k záznamům, které maji dočasný ident (ident začína s `X`).
* `porovani stavu` - Povinné pokud vybrán druh `Stav`. Vyberá se operátor porovnání (<, =, >).
* `stav` - Povinné pokud vybrán druh `Stav`. Vyberá se stav který se má porovnávat.
* `vazba na konkretni opravneni` - Vyberá se pokud se mají 2 a více konkretních oprávnení splnit spolu.

