```
PUT _security/role/all_privileges_role
{
  "cluster": ["all"],
  "indices": [
    {
      "names": ["*"],
      "privileges": ["all"]
    }
  ],
  "applications": [
    {
      "application": "*",
      "privileges": ["*"],
      "resources": ["*"]
    }
  ],
  "run_as": ["*"],
  "metadata": {},
  "transient_metadata": {
    "enabled": true
  }
}


PUT _security/user/superuser
{
  "password": "",
  "roles": ["all_privileges_role"]
}
```