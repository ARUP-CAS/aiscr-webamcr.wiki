Tato stránka popisuje změny provedené v aplikaci v rámci jednotlivých nasazených verzí.

Jednotlivé verze odpovídají oficiálním release v: https://github.com/ARUP-CAS/aiscr-webamcr/releases

Aktuálně nasazená verze aplikace je vždy uvedena v jejím zápatí.

_Popis změn byl zaveden od verze 1.2.0. Předchozí informace budou postupně doplněny zpětně._

# v1.2.0
**Hlavní změny**
* #3013 - Uživatel má nyní možnost ve správě svého účtu požádat o jeho odstranění. V případě, že účet nemůže být z technických důvodů zcela odstraněn, dojde k pseudonymizaci. O vypořádání je uživatel vždy informován emailem.
* #3068 - Nově je možné hromadně vracet odeslané dokumenty napojené na konkrétní archeologický záznam.
* #975 - Archiváři nově mají možnost přímo stahovat starší verze záznamů a souborů z dostupné v repozitáři Fedora. Možnost je dostupná v přes historii každého záznamu.
* #3284 - Uživatelé mají v menu projektu nově možnost požádat o jeho zrušení v případech, kdy není možné navrhnout projekt ke zrušení běžným způsobem (jde např. o již zahájené projekty). Případné zrušení vždy předem vyhodnotí archivář a uživatele informuje o dalším postupu.

**Úpravy chování**
* #2854 - Při aktualizaci záznamů v repozitáři Fedora nyní dochází k uložení uživatele provádějícího změnu.
* #3218 - Došlo k optimalizaci přidělování ID pro uživatele, osoby, organizace a hesla v souvislosti s přípravou funkce pro hromadné importy.
* #3129, 3348 - Komplexní úprava buildování docker images a pročištění repozitáře od zastaralých skriptů.
* #3326 - Volání aktualizace Digitálního archivu AMČR bylo upraveno tak, aby se dotýkalo pouze operací vedoucích aktualizaci kontejnerů v repozitáři Fedora.
* #3392 - Nastavení systémových oprávnění je nově spravováno v repozitáři kódu a dochází k jeho automatickému načtení při startu aplikace. Byla zavedena automatická kontrola pokrytí všech URL adres.
* #3293 - Potvrzení o zrušení projektu je nově odesíláno i při automatickém zrušení starých nepřihlášených projektů.

**Opravy**
* #3497 - Byl odstraněn chybový stav, kdy se při zápisu oznámení vytvořila prázdná transakce.
* #3495 - Byla odstraněn problém s uzavíráním projektu, kdy uživatel chce uzavřít projekt s navázanou akcí ve stavu AZ2 a tato akce má připojený dokument ve stavu D1.
* #3481 - Byla opravena chyba výpisu, kdy byly u akcí chybně uváděny údaje o odložení či nahrazení NZ.
* #3465 - Byl odstraněn problém s překryvem některých ovládacích prvků v mapách.
* #3214 - Byla ošetřena výjimka, kdy systém nedostane odpověď od repozitáře Fedora.
* #3439, 3340, 3275 - Optimalizace používání JavaSript a opravy zabezpečení.
* #3425, 3327 - Byly opraveny chyby v odstraňování GPS údajů z EXIF souboru v AMČR-PAS.
* #3368 - Došlo k optimalizaci nahrávání překladů a doplnění chybějících klíčů.
* #3364 - Opravena chyba při duplicitním pokusu o vyžádání autentizačního tokenu.
* #3366 - V dropzone pro nahrávání souborů byly omezeny funkce pro odstranění souborů při probíhajícím uploadu a možnost přechodu na jinou stránku z důvodu potenciálního konfliktu transakcí.
* #3362 - Oprava generování metadat při mazání uživatele.
* #3343 - Oprava informace o typu kontejneru v repozitáři Fedora při opakovaném mazání a obnově.
* #3292 - Oprava problému s odesíláním emailu s potvrzením o aktivaci uživatele.
* #3289 - Byla komplexně revidována a opravena funkce pro kontrolu geometrií PIAN a zlepšeno informování uživatele o zjištěných problémech.
* #3281 - Oprava problém se souběžným připojováním více dokumentů k archeologickým záznamům.
* #3273 - Došlo ke komplexní revizi fungování antivirové kontroly a opravám souvisejících chyb.
* #3252 - Byly odstraněny chyby chování okna pro výběr připojených záznamů.
* #3250 - Byly ošetřeny některé neodchycené výjimky při chybějících návratových hodnotách.

**Ostatní**
* #3462 - Byla odhalena chyba ve volání fcr:versions repozitáře Fedora. Dočasně došlo k deaktivaci cache pro nastavení efektivních oprávnění, a to do doby vyřešení problému na straně Fedory.
* #3291 - Byla upravena interní skladba adresářů používaných při administraci aplikace.
* #3290 - Byla upraveno používání emailového serveru pro zajištění lepší stability a monitoringu odeslání zpráv.
* #715 - Byl dokončen kompletní převod aplikace do anglického jazyka, vč. zasílaných emailů. Byla upravena textace vybraných emailů.
* #3432 - Byly aktualizovány údaje VPN užívané při automatizovaném nasazení.
* #2707 - Došlo ke kompletní refaktorizaci funkce pro nahrávání souborů a doplnění související dokumentace.
* #3139, 3428. 3253 - Byly doplněna a aktualizována dokumentace testů. Byl zaveden mechanismus pro automatické generování dokumentace. Testy je nově možné spouště přímo z prostředí GitHub pomocí workflows.
* #3295 - Vyřazení isort a black ze závislostí (užívány pouze pro pre-commit skripty).
* #3282 - Optimalizace logování.
* #3397 - Optimalizace čtení údajů z DB.
* #993, 3393 - Komplexní revize dokumentace a zrušení zastaralých stránek Wiki.
* #3111 - Byly zavedeny denní zálohy pro monitoring v Prometheu.
* #3008 - Sytém byl pročištěn od nepotvrzených PIAN bez napojení na dokumentační jednotku, které vznikly v důsledku dřívějších chyb.
* #3306 - Pomocné funkce pro administraci byly refaktorizovány, zdokumentovány a sjednoceny.
* #3274 - Proběhla optimalizace nastavení běhu Django na serveru.
* Byly implementovány hlavní součásti hromadného importu záznamů. Plnohodnotné zavedení je plánováno až po odladění ve verzi 1.2.1.
* Proběhla průběžná aktualizace softwarových knihoven na nejvyšší dostupné verze.