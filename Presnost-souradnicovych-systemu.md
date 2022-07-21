# Definovana presnost

## Zadání
Nastavit maximální přesnost pomocí přípustných řádů v daném souřadném systému, a to max na úrovni cm - zbytek lze ořezávat (zbytečně skladujeme falešně "přesná" data):

    WGS-84 - 7 řádů
    S-JTSK - 2 řády


# Migrace presnosti pro stavajici DB
Pro migraci presnosti stavajicich dat je pouzita funkce [ST_ReducePrecision](https://postgis.net/docs/ST_ReducePrecision.html).

## Ukazka použití
```
SELECT ST_AsText(ST_ReducePrecision('POINT(1.412 19.323)', 0.1));
    st_astext
-----------------
 POINT(1.4 19.3)
```

## Provedené migrace

### Samostatny nalez

WGS-84:
```
--Vyhledat
SELECT st_astext(geom) FROM public.samostatny_nalez  
WHERE geom IS NOT NULL and st_astext(geom)<>st_astext(ST_ReducePrecision(geom,0.0000001));
--Nahradit
UPDATE public.samostatny_nalez  SET geom=ST_ReducePrecision(geom,0.0000001)
WHERE geom IS NOT NULL and st_astext(geom)<>st_astext(ST_ReducePrecision(geom,0.0000001));
--Kontrola
SELECT st_astext(geom),ident_cely FROM public.samostatny_nalez  
WHERE ST_IsValid(geom)='false';
```
S-JTSK
```
--Vyhledat
SELECT st_astext(geom_sjtsk) FROM public.samostatny_nalez  
WHERE geom_sjtsk IS NOT NULL and st_astext(geom_sjtsk)<>st_astext(ST_ReducePrecision(geom_sjtsk,0.01));
--Nahradit
UPDATE public.samostatny_nalez  SET geom_sjtsk=ST_ReducePrecision(geom_sjtsk,0.01)
WHERE geom_sjtsk IS NOT NULL and st_astext(geom_sjtsk)<>st_astext(ST_ReducePrecision(geom_sjtsk,0.01));
--Kontrola
SELECT st_astext(geom_sjtsk),ident_cely FROM public.samostatny_nalez  
WHERE ST_IsValid(geom_sjtsk)='false'
```
### Dokument 3D
WGS-84:
```
--Vyhledat
SELECT st_astext(geom) FROM public.dokument_extra_data  
WHERE geom IS NOT NULL and st_astext(geom)<>st_astext(ST_ReducePrecision(geom,0.0000001));
--Nahradit
UPDATE public.dokument_extra_data  SET geom=ST_ReducePrecision(geom,0.0000001)
WHERE geom IS NOT NULL and st_astext(geom)<>st_astext(ST_ReducePrecision(geom,0.0000001));
--Kontrola
SELECT st_astext(geom),id FROM public.dokument_extra_data  
WHERE ST_IsValid(geom)='false';
```

### Projekt
WGS-84:
```
--Vyhledat
SELECT count(*) FROM public.projekt  
WHERE geom IS NOT NULL and st_astext(geom)<>st_astext(ST_ReducePrecision(geom,0.0000001));
--Nahradit
UPDATE public.projekt  SET geom=ST_ReducePrecision(geom,0.0000001)
WHERE geom IS NOT NULL and st_astext(geom)<>st_astext(ST_ReducePrecision(geom,0.0000001));
--Kontrola
SELECT st_astext(geom),id FROM public.projekt  
WHERE ST_IsValid(geom)='false';
```

### Pian
WGS-84:
```
--Vyhledat soucasne chyby geometrie
SELECT count(*) FROM public.pian  
WHERE geom IS NOT NULL and ST_IsValid(geom)<>'true';
--Upravit soucasne chyby geometrie
UPDATE public.pian  SET geom=st_makeValid(geom)
WHERE geom IS NOT NULL and ST_IsValid(geom)<>'true';

--Vyhledat
SELECT count(*) FROM public.pian  
WHERE geom IS NOT NULL and st_astext(geom)<>st_astext(ST_ReducePrecision(geom,0.0000001));
--Nahradit
UPDATE public.pian  SET geom=ST_ReducePrecision(geom,0.0000001)
WHERE geom IS NOT NULL and st_astext(geom)<>st_astext(ST_ReducePrecision(geom,0.0000001));
--Kontrola
SELECT st_astext(geom),id FROM public.pian  
WHERE ST_IsValid(geom)<>'true';
```





S-JTSK
```
--Vyhledat soucasne chyby geometrie
SELECT count(*) FROM public.pian  
WHERE geom_sjtsk IS NOT NULL and ST_IsValid(geom_sjtsk)<>'true';
--Upravit soucasne chyby geometrie
UPDATE public.pian  SET geom=st_makeValid(geom_sjtsk)
WHERE geom_sjtsk IS NOT NULL and ST_IsValid(geom_sjtsk)<>'true';
--Vyhledat
SELECT st_astext(geom_sjtsk) FROM public.pian  
WHERE geom_sjtsk IS NOT NULL and st_astext(geom_sjtsk)<>st_astext(ST_ReducePrecision(geom_sjtsk,0.01));
--Nahradit
UPDATE public.pian  SET geom_sjtsk=ST_ReducePrecision(geom_sjtsk,0.01)
WHERE geom_sjtsk IS NOT NULL and st_astext(geom_sjtsk)<>st_astext(ST_ReducePrecision(geom_sjtsk,0.01));
--Kontrola
SELECT st_astext(geom_sjtsk),ident_cely FROM public.pian  
WHERE ST_IsValid(geom_sjtsk)<>'true';
```

