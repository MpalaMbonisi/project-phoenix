# phoenix_app

Prepares Phoenix app servers: writes the DB connection file, creates the
service users, and manages the `phoenix` local fact.

## Requirements

- Ubuntu 24.04
- An inventory group `dbservers`: the DB host address is read from `hostvars`.
- Fact gathering enabled (the status fact is read from `ansible_local`).

## Variables

| Variable | Default | Description |
|---|---|---|
| `phoenix_app_db_name` | `phoenix_db` | Database name written to the config |
| `phoenix_app_db_port` | `5432` | Database port written to the config |
| `phoenix_app_services` | `[]` | Service users; each needs `name`, `id`, `shell` |
| `phoenix_app_state` | existing fact, else `active` | Status written to the fact file |
| `target_state` | undefined | Extra var (`-e`) to override the status |

## Dependencies

None.

## Example

```yaml
- hosts: appservers
  become: true
  roles:
    - phoenix_app
```

## Files created

- `/etc/phoenix/db_connection.conf`
- `/etc/ansible/facts.d/phoenix.fact`

## License

Private project, all rights reserved.