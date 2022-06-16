# Uploadute soubory se na servru kde bezi aplikace ulozi do:

**/var/lib/docker/volumes/<container_name>_static_data/_data/media/soubory/RRRR/MM/DD**

Kde <containter_name> je jmeno docker kontejneru aplikace.

## Podporovane soubory podle stranky:
1. "nahrat-soubor/pas/":
   * image/*
2. "nahrat-soubor/dokument/"
   * application/pdf
3. "nahrat-soubor/projekt/"
   * image/*
   * ".zip
   * .ZIP
   * .rar
   * .RAR
   * .7z
   * .7Z
   * application/vnd.ms-excel
   * application/vnd.openxmlformats-officedocument.wordprocessingml.document
   * application/docx
   * application/pdf
   * text/plain
   * application/msword
   * application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
   * application/vnd.oasis.opendocument.text
   * application/vnd.oasis.opendocument.spreadsheet

## Poznamky:
1. Pro spravnou funkci uploadu a stahovani/mazani souboru je klicovy sloupec **soubor.path** ktery obsahuje cestu k souboru.
2. Cesta k soubou je relativni napr soubory/2021/07/01/2937995434_archeologie.txt v dockeru ukazuje na /var/lib/docker/volumes/<container_name>_static_data/_data/media/soubory/2021/07/01/2937995434_archeologie.txt v docker hostu