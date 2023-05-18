# Aplikaci lze nasadit do na development/test prostredi nasledovne:

### Na test (192.168.254.30):
* Create Release 
* Apply migration 
* `docker pull aiscr_proxy && docker pull aiscr_prod`
* `docker stack deploy --compose-file docker-compose-production-proxy.yml aiscr && docker stack deploy --compose-file docker-compose-production.yml aiscr`