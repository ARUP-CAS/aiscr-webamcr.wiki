Vyčištění databáze - smazání všech záznamů s úrovní DEBUG.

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