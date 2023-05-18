Pro logování je třeba využívat výhradně nástroj structlog. Import a vytvoření instance pro logování je níže.

```py
import structlog
logger_s = structlog.get_logger(__name__)
```

Při vytvoření zprávy je možné používat standardní úrovně (debug, info atd.). Ze zprávy musí být jednoznačně identifikovatelné, odkud byla odeslána, tj. je nutné do prvního parametru vložit označení **aplikace, skriptu, třídy, metody a události**, která zprávu generuje. Dále je možné jako další pojmenované parametry vložit dodatečné informace, například chyby ve formuláři.

```py
logger_s.debug("dj.views.detail.adb_zapsat_vyskove_body.form_set_is_not_valid", errors=formset.errors)
```