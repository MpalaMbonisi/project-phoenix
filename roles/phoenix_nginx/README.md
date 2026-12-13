# phoenix_nginx

Installs a pinned nginx from nginx.org and configures it as a load balancer
for the Phoenix app servers.

## Requirements

- Ubuntu 24.04
- The `appservers` play must run first: the template reads each app server's
  `phoenix` local fact and `ansible_host` from `hostvars`.

## Variables

| Variable | Default | Description |
|---|---|---|
| `phoenix_nginx_version` | `1.30.8-1` | Pinned package version (held with dpkg) |
| `phoenix_nginx_listen_port` | `80` | Port the load balancer listens on |
| `phoenix_nginx_backend_port` | `80` | Port the app servers serve on |
| `phoenix_nginx_config` | `/etc/nginx/nginx.conf` | Path of the main config |
| `phoenix_nginx_docroot` | `/usr/share/nginx/html` | Web root |
| `phoenix_nginx_limit_nofile` | `65536` | systemd `LimitNOFILE` for nginx |
| `phoenix_nginx_index_title` | `Phoenix` | Title in the index page |

## Dependencies

None.

## Example

```yaml
- hosts: balancers
  become: true
  roles:
    - role: phoenix_nginx
      vars:
        phoenix_nginx_listen_port: 8080
```

## Notes

- Only app servers whose `phoenix` fact is `active` join the upstream.
- The stock `conf.d/default.conf` is removed.

## License

Private project, all rights reserved.