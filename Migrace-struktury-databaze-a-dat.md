# Spusteni migracnich skriptu:
* Vsechny soubory potrebne pro migraci aplikace jsou ve slozce /migrace
* Migrace migruje struktutu i data databaze pomoci SQL prikazu ktere lze spustit skriptem _run_all.sh_
* Skript je nastaven aby migroval databazi prod_zaloha_backup do nove databaze prod_zaloha (databaze prod_zaloha_backup musi existovat a musi obsahovat data v puvodni strukture produkce)
* Krome mikrace databaze se dela taky oprava dat a migrace hashu hesel (v chyby_dat.sql a encrypt_passwords.py)
* Vystup migrace se prepisuje do logu migrce_all.log
# Ladeni a debugovani migracnich skriptu
* Na servru 30 lze migraci spustit z /var/lib/pgsql/aiscr-webamcr/migrace pod uzivatelem postgres (tady jsi lze taky doladit -> kazde spusteni vychazi z databaze prod_zaloha_backup, takze ho lze poustet reprodukovane/opakovane)