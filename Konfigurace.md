# Konfigurace aplikace:

## Nastaveni aplikace:
1. ve slozce webclient\webclient\settings\ jsou nastaveni aplikace (spolecne hodnoty pro develop/test a produkci) jsou v base.py, specificka nastaveni jsou pak v odpovidajicich souborech (dev.py a production.py). Pro testovaci prostredi se pouziva produkcni nastaveni (s webovym servrem jako proxy).
2. ve slozce webclient\webclient\settings\ musi byt soubor secrets.json

## Konstanty aplikace:
1. webclient\heslar\hesla.py - konstanty hesel
2. webclient\core\constants.py - obecne konstanty
3. webclient\core\message_constants.py - konstanty django message notifikaci 
