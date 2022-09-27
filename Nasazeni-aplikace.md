# Aplikaci lze nasadit do na development/test prostredi nasledovne:

### Na test (192.168.254.30):
* cd do repozitare /home/amcr/aiscr-webamcr jako root user zavolat ./deploy_proxy.sh
* v ramci spousteciho scriptu se vytvareji lokalizacne soubory, pripadne kopiruji a updatuji z volume a pak zpatky presouvaji na volume dockeru
* pripadne je mozne lokalizacne soubory menit primo ve volume: `/var/lib/docker/volumes/<container_name>_locale_data/_data/`
### Na develop (192.168.254.24):
* cd do repozitare /home/skvarla/aiscr-amcr-webclient jako root user zavolat ./deploy_proxy.sh
* v ramci spousteciho scriptu se vytvareji lokalizacne soubory, pripadne kopiruji a updatuji z volume a pak zpatky presouvaji na volume dockeru
* pripadne je mozne lokalizacne soubory menit primo ve volume: `/var/lib/docker/volumes/<container_name>_locale_data/_data/`
## deploy_proxy.sh:
* Udela pull dev branche
* Skontroluje ci bezi container s nginx proxy
    * pokud nebezi, tak spusti docker-production-proxy
* Spusti docker-production

# Nasazeni do produkce:
TODO