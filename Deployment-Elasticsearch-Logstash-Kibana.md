Nastavení hesel systémových účtů:
```
docker exec -it git_aiscr_elasticsearch_1 bin/elasticsearch-setup-passwords interactive
```

Po nastavení je nutné restartovat kontejner s Kibanou a vytvořit index `amcr` s využitím konzole.

```
PUT /amcr
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  }
}
```

Dále je nutné vytvořit roli `amcr` a uživatele `amcr` a nastavit mu stejné heslo jako v konfiguračním souboru `logstash.conf`. To je možné přes rozhraní systému Kibana

## Vyčištění databáze

Pokud je v databázi příliš mnoho záznamů, je možné uvolnit místo smazáním všech záznamů s úrovní DEBUG.

```
POST /amcr/_delete_by_query
{
  "query": { 
    "term": {
      "level.keyword": "DEBUG"
    }
  }
}
```