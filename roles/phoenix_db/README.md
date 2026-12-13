# phoenix_db

Installs PostgreSQL from the PGDG repository, allows the application user to
connect from the lab network, and creates the Phoenix database and user.

## Requirements

- Ubuntu 24.04
- Collection `community.postgresql`
- Variable `phoenix_db_name` and `phoenix_db_password` must be set (for example
  in `group_vars/dbservers.yml`; use Vault for the password).

## Variables

| Variable | Default | Description |
|---|---|---|
| `phoenix_postgres_version` | `15` | PostgreSQL major version |
| `phoenix_db_user` | `phoenix_user` | Application database user |
| `phoenix_db_allowed_cidr` | `192.168.122.0/24` | Network allowed in `pg_hba.conf` |
| `phoenix_db_name` | none | Database name (required) |
| `phoenix_db_password` | none | User password (required) |

## Dependencies

- `geerlingguy.ntp` (installed via `requirements.yml`)

## Example

```yaml
- hosts: dbservers
  become: true
  roles:
    - phoenix_db
```

## License

Private project, all rights reserved.