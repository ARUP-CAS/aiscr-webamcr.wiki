Tato stránka popisuje změny provedené v aplikaci v rámci jednotlivých nasazených verzí.

Jednotlivé verze odpovídají oficiálním release v: https://github.com/ARUP-CAS/aiscr-webamcr/releases

Aktuálně nasazená verze aplikace je vždy uvedena v jejím zápatí.

_Popis změn byl zaveden od verze 1.2.0. Předchozí informace budou postupně doplněny zpětně._

# v1.3.2
**Opravy**
* #3913 - Drobné optimalizace logování a výjimek.
* #3915 - Doplněno odchycení chyby při smazání kopírovaného záznamu v PAS před uložením nové verze (uživateli je vráceno 404).
* #3916 - Opravena chyba, která způsobila zablokování možnosti vytvořit nový záznam o nálezu v PAS / projektové akce po opakovaném smazání a obnovení posledního záznamu u projektu.
* #3917 - Opravena chyba zobrazení při výběru licence.
* #3923 - Přidáno správné odchycení chyby při zadávání katastru v oznámení.

**Ostatní**
* #3900 - Optimalizace nastavení zdrojů pro Elasticsearch, aby nedocházelo k přetečení paměti.

# v1.3.1
**Opravy**
* #3906 - Odstraněn problém, kdy při kopírování záznamu v PAS došlo k replikaci IGSN.
* #3904 - Opraveny problémy s PDF přílohami automatických emailů.
* #3902 - Opraven problém s deduplikací výsledků před zobrazením výsledků filtrace.
* #3907 - Opravena chyba validace při archivaci záznamů v PAS, která způsobovala falešně pozitivní hlášky o existenci právě zapisovaného IGSN.
* #3897 - Opravena možnost aktivace dark mode pro účely testování před uvedením do produkce.
* #3918 - Vyřešení problému s chybějícími daty v exportech.

# v1.3.0
**Hlavní změny**
* #2065 - Byla nasazena nová verze Bootstrap v5, zaveden nový design přihlašovací stránky a odvozených stránek a revidováno responsivní chování aplikace.
* #3699 - Záznamy nově obsahují informace o důvodech posledního vrácení stavu záznamu, pokud nedošlo k jejich vypořádání.
* #3565 - Tabulka s výběrem projektů nově obsahuje sloupec Oznamovatel (viditelnost údajů se řídí oprávněními uživatele). Sloupec je třeba si aktivovat v nastavení zobrazení.
* #3249 - Při provedení konkurenčních úprav nad jedním záznamem je nyní uživatel upozorněn na změny provedené jiným uživatelem a je vynuceno zahájení zápisu nad správnou verzí záznamu.
* #2722 - Nově lze vyhledávat v poznámce v historii záznamů, a to jak přímo, tak nepřímo při hledání dočasných ID pomocí filtrace v poli ID. Nově též bylo přidáno automatické přesměrování pro dočasná ID v adresách https://amcr.aiscr.cz/id/xxx - tyto odkazy tak lze používat jako plně stabilní URL adresy záznamů v AMČR.
* #3136 - Na emaily amcr@arup.cas.cz a amcr@arub.cz jsou nově zasílána upozornění o nevypořádaných akcích čekajících déle než 90 dní od posledního odeslání k archivaci.

**Úpravy chování**
* #3657 - Fedora nově ukládá reference mezi kontejnery jako vazby místo prostých řetězců.
* #3526 - Úprava a zpřehlednění rozložení menu v administraci.
* #3504 - Nově je možné zastavit upload souborů v průběhu nahrávání.
* #3694 - Doplněno chybějící ověření závislostí při změně typu projektu - nově není možné typ změnit, pokud projekt obsahuje nepodporované vazby.
* #3507 - Do administrace doplněno sledování logu emailové komunikace a možnost odeslání testovacího emailu, který se odesílá automaticky též při novém nasazení aplikace.

**Opravy**
* #3853 - Oprava neodchycené chyby při konfliktu úprav PIAN.
* #3849 - Oprava chyby ověření uživatele při použití více oken a přihlášení při zápisu oznámení.
* #3800 - Oprava problému s načítáním fontů.
* #3732 - Oprava ověření cross-origin pro OpenStreetMaps.
* #3731 - Oprava validace při práci s dokumentačními jednotkami ve více oknech.
* #3525 - Ošetřena možnost práce s nevalidní geometrií PIAN pocházející ze starších dat.
* #3544 - Opraveno logování výjimek pro reCaptcha.
* #3522 - Opraveny textace tooltipů pro nástroje vyhledávání v mapě.
* #3485 - Do navigace v technické dokumentaci byly zařazeny původně osiřelé stránky.
* #2949 - Oprava déle evidované chyby při odebírání vybraných hodnot z asynchronních seznamů.
* #3477 - Opravena chyba při deaktivaci právě přihlášeného uživatele administrátorem.
* #3850 - Opravena chyba způsobující absenci údaje o počtu stran u automaticky generovaných dokumentů.
* #3823 - Ošetřena výjimka při výpadku komunikace s repozitářem a doplněn monitoring interní komunikace přes DNS.
* #3503 - Odstraněna nekonzistence při mazání dat z nedokončených oznámení nových projektů.

**Ostatní**
* #715 - Bylo provedeno ladění některých překladů a textace emailů.
* #3484 - Nastavena nová pre-commit pravidla a funkce pro správu kódu a generování dokumentace.
* #3430 - Pro správu JavaScript knihoven je nově používán registr npm. Došlo k revizi a aktualizaci všech použitých knihoven. Byla též zavedena lepší automatická aktualizace Docker images a automatická aktualizace související dokumentace.
* #943 - Byla významně rozšířena, revidována a doplněna dokumentace kódu a odvozená technická dokumentace.
* #3581 - Databáze sloužící jako index Fedory byla převedená z kontejneru do trvalého svazku.
* #3290 - Byla zavedena lokální emailová fronta pro lepší monitoring a stabilitu emailové komunikace v aplikaci.
* #3463 - Nastaven nový způsob komunikace mezi kontejnery v rámci Docker obcházející DNS.
* #3185 - Doplnění chybějících zálohování pro logy některých systémových komponent.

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