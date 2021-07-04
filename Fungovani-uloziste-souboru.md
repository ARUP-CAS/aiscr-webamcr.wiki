# Uploadute soubory se na servru kde bezi aplikace ulozi do:

**/var/lib/docker/volumes/<container_name>_static_data/_data/media/soubory/RRRR/MM/DD**

Kde <containter_name> je jmeno docker kontejneru aplikace.

## Poznamky:
1. Pro spravnou funkci uploadu a stahovani/mazani souboru je klicovy sloupec **soubor.path** ktery obsahuje cestu k souboru.
2. Cesta k soubou je relativni napr soubory/2021/07/01/2937995434_archeologie.txt v dockeru ukazuje na /var/lib/docker/volumes/<container_name>_static_data/_data/media/soubory/2021/07/01/2937995434_archeologie.txt v docker hostu