Oprávnění využívá model `Opravneni` a umožňuje řídit přístup k pohledům a záznamům.

Model se nastavuje s využitím následujících polí:
* `opravneni` - nastavení úrovně oprávnění. Pole má následující možnosti:
    * `NIC` - přístup k pohledu není povolen.
    * `VLASTNI` - přístup k vlastním záznamům.
    * `ORGANIZACE` - přístup k záznamům, které patří uživatelům ze stejné organizace.
    * `VSE` - přístup ke všem záznamům.
* `opravneni_dle_stavu` - možnost nastavit přístup na základě stavu konkrétního záznamu.
* `role` - uživatelská role, pro kterou je oprávnění nastaveno.
Vazba na pohled je podle adresy - pole `aplikace` a `adresa_v_aplikaci`.