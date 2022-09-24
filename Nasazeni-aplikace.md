# Aplikaci lze nasadit do na development/test prostredi nasledovne:

### Na test (192.168.254.30):
* cd do repozitare /home/amcr/aiscr-webamcr jako root user zavolat ./deploy_proxy.sh
* pri prvnim nasazeni potrebne spustit makemessages pro vytvoreni souboru prekladu. Ty se ukladaji na volume, takze neni potreba dalsihou spousteni pokud se volume nesmaze. `docker exec <container_name> python3 ./manage.py makemessages -l cs` (to same pro en)
* pripadne je mozne message soubory nakopirovat do `/var/lib/docker/volumes/<container_name>_locale_data/_data/`
### Na develop (192.168.254.24):
* cd do repozitare /home/skvarla/aiscr-amcr-webclient jako root user zavolat ./deploy_proxy.sh
* pri prvnim nasazeni potrebne spustit makemessages pro vytvoreni souboru prekladu. Ty se ukladaji na volume, takze neni potreba dalsihou spousteni pokud se volume nesmaze. `docker exec <container_name> python3 ./manage.py makemessages -l cs` (to same pro en)
* pripadne je mozne message soubory nakopirovat do `/var/lib/docker/volumes/<container_name>_locale_data/_data/`
## deploy_proxy.sh:
* Udela pull dev branche
* Skontroluje ci bezi container s nginx proxy
    * pokud nebezi, tak spusti docker-production-proxy
* Spusti docker-production

# Nasazeni do produkce:
TODO