## Požadavky na validaci geometrie
1. Kontrolovat Self-intersection pro linii a polygon
1. Kontrolovat Příliš krátké segmenty
1. Zajistit uložení Polygonu pouze se třemi a více vertexy
1. Zakazat: Null geometry
1. Multipart feature nesmí být nikdy ze vstupu

## Implementace
1. Geometrie je na server AMČR posílán ve formátu e OGC Well-Known text "WKT" [link](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry)
1. Nejprve je určen **pomocný typ** geometrie: "MULTI", "POINT", "LINIE","POLYGON"
1. Pak je převedena [ST_GeomFromText](https://postgis.net/docs/ST_GeomFromText.html) WKT na interní formát Postgisu nad kterým je definováno SQL/MM API pro rychlou práci 
1. Pokud dojde k chybě v převodu je propagována chyba "Parse error" (Pro AMČR prakticky pouze případy, kdy má geometrie málo nebo hodně souřadnic v rámci libovolného bodu)
1. Proveden [test](https://postgis.net/docs/ST_IsEmpty.html) zda geometrie není prázdný 
1. Proveden test validity geometrie, pokud není validní tak je propagována chyba "Not Valid" (Pro AMČR prakticky pouze případy, kdy polygon nemá  min. 3 vertexy (4 body) nebo první a poslední bod není stejný)
1 . Test zda je geometrie dle ["Simple feature specifikace"](https://postgis.net/docs/ST_IsSimple.html) (Pro AMČR prakticky pouze případy,kdy se geometrie protíná)
1. Test [počtu geometrií](ST_NumGeometries) na vstupu, pokud je na vstupu Kolekce nebo jiná Multi-geometrie je vrácena chyba "Geometry is multipart"
1. Pokud je **pomocný typ** "LINIE" je provedena kontrola min. vzdálenosti dvou po sobě jdoucích bodů pro celou linii
1. Pokud je **pomocný typ** "POLYGON" pak je provedena kontrola min. vzdálenosti pro každou samostatnou linii polygonu (vnitřní/vnější obálka)
1. Pokud geometrie neobsahuje zádné víše uvedené  chyby je prohlášena za validní

## Sada testů/příkladů pro validaci geometrie
### Validace přesnosti zadaných bodů
* Pro geometrii S-JTSK se uvažuje minimálně 0.3m polohového vzdálenosti mezi dvěmy po sobě jdoucími body  
* Pro geometrii WGS-84 se uvažuje minimálně 0.000001° polohového vzdálenosti mezi dvěmy po sobě jdoucími body  
**Chyba typu "Min. length of line excessed" je použita pokud je vzdálenost mezi libovolnými dvěma po sobě jdoucími body menší**
#Validace geometrie

### Validace Bodu
* Samostatný bod je vždy validní
* Pokud bod nemá zadanou geometrii, pak je bod vždy nevalidní a dochází k chybě "Parse-error"
* Pokud bod má více než 3 souřadnice, pak je bod vždy nevalidní a dochází k chybě "Parse-error"
* Pokud bod má práznou geometrii, je vrácena chyba "Geometry-empty"

**Pouze první stav je validní, ostatní jsou brány jako nevalidní**
```
select validateGeom('POINT(1 1)'),'valid';
select validateGeom('Point()'),'Parse error';
select validateGeom('POINT(1 1 0 2 5)'),'Parse error';
select validateGeom('POINT EMPTY'),'Geometry is empty';
```

### Validace Linie
* Pokud je linie triviální pak je vždy validní
* Pokud se geometrie protíná, pak není validní a  "Geometry is not simple"
* Pokud má linie práznou geometrii, je vrácena chyba "Geometry-empty"
* Pokud nemá linie zadané všechny body 2 souřadnicemi pak je geometrie nevalidní a dochází k chybě "Parse-error"
* Pokud má linie zadané alespoň jeden bod 4+ souřadnicemi pak je geometrie nevalidní a dochází k chybě "Parse-error"

**Pouze první stav je validní, ostatní jsou brány jako nevalidní**
```
select validateGeom('LINESTRING(0 0, 1 10 )'),'valid';
select validateGeom('LINESTRING (10 10, 10 30, 20 20, 0 20)'),'Geometry is not simple';
select validateGeom('LINESTRING EMPTY'),'Geometry is empty';
select validateGeom('LINESTRING (10 10, 10 )'),'Parse error';
select validateGeom('LINESTRING (10 10, 10 20 30 40)'),'Parse error';
```
### Validace Polygonu
* Polygon je validní pouze pokud je uzavřený a neprotíná se
* Polygon je validní i v případě, že má vnitřní hranici "díru" za předpoladu, že nedochází k dotyku/protnutí vnější a vnitřní hranice 
* Pokud nemá polygon zadaný všechny body 2 souřadnicemi pak je geometrie nevalidní a dochází k chybě "Parse-error"
* Pokud má polygon zadaný alespoň jeden bod 4+ souřadnicemi pak je geometrie nevalidní a dochází k chybě "Parse-error"
* Pokud je polygon zadán méně než 4 body nebo není první a poslední bod stejnýpak je geometrie nevalidní a dochází k chybě "Parse-error"
```
select validateGeom('POLYGON ((30 10, 40 40, 20 40, 10 20, 30 10))'),'valid';
select validateGeom('POLYGON ((35 10, 45 45, 15 40, 10 20, 35 10),(20 30, 35 35, 30 20, 20 30))'),'valid';
```
### Validace Multi-Geometrii a Kolekcí
* Pro potřeby AMČR jsou při vstupu všechny multi-geometrie a kolekce označeny chybou "Geometry is multipart"
```
select validateGeom('MULTIPOINT ((10 40), (40 30), (20 20), (30 10))'),'Geometry is multipart';
select validateGeom('MULTIPOINT (10 40, 40 30, 20 20, 30 10)'),'Geometry is multipart';
select validateGeom('MULTILINESTRING ((10 10, 20 20, 10 40),(40 40, 30 30, 40 20, 30 10))'),'Geometry is multipart';
select validateGeom('MULTIPOLYGON (((30 20, 45 40, 10 40, 30 20)),((15 5, 40 10, 10 20, 5 10, 15 5)))'),'Geometry is multipart';
select validateGeom('MULTIPOLYGON (((40 40, 20 45, 45 30, 40 40)),((20 35, 10 30, 10 10, 30 5, 45 20, 20 35),
(30 20, 20 15, 20 25, 30 20)))'),'Geometry is multipart';
select validateGeom('GEOMETRYCOLLECTION (POINT (40 10),
LINESTRING (10 10, 20 20, 10 40),
POLYGON ((40 40, 20 45, 45 30, 40 40)))'),'Geometry is multipart';
```
## Rychla kontrola validity v databazi
### Validace Pian
```
--WGS-84
SELECT id, validateGeom(st_astext(geom)),st_astext(geom) FROM public.pian  
WHERE geom IS NOT NULL AND validateGeom(st_astext(geom))<>'valid'
--S-JTSK
SELECT id, validateGeom(st_astext(geom_sjtsk)),st_astext(geom_sjtsk) FROM public.pian  
WHERE geom_sjtsk IS NOT NULL AND validateGeom(st_astext(geom_sjtsk))<>'valid';
--statistika
SELECT validateGeom(st_astext(geom)), COUNT(*) FROM public.pian  
WHERE geom IS NOT NULL AND validateGeom(st_astext(geom))<>'valid'
GROUP BY validateGeom(st_astext(geom))
```
![obrazek](https://user-images.githubusercontent.com/77389730/183938549-e5eabf20-e2db-4564-b621-e62113534293.png)
