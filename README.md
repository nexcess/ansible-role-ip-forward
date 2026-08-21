# ansible-role-ip-forward

Ansible role that turns a RHEL/CentOS gateway host into an IPv4 router: it enables kernel IP
forwarding and stages a NAT rule for whichever role applies firewall rules on the host.

See [AGENTS.md](AGENTS.md) for how the role is structured, what each task file does, and how to
verify a change — this file covers install and usage only.

## Requirements

RHEL and its derivatives only (EL 6/7, per `meta/main.yml`).

## Role Variables

See `defaults/main.yml`.

## Dependencies

- `nexcess.server`

## Add to Requirements

```yaml
- src: https://github.com/nexcess/ansible-role-ip-forward.git
  name: nexcess.ip-forward
```

## Example Playbook

```yaml
- hosts: gateway
  roles:
    - nexcess.ip-forward
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT / BSD
