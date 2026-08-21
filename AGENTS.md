# ansible-role-ip-forward

Ansible role that turns a RHEL/CentOS gateway host into an IPv4 router: it enables kernel IP
forwarding and stages a NAT rule for whichever role applies firewall rules on the host.

## Architecture in a paragraph

This role exists so a designated gateway node can route traffic for the other hosts in a play
(their "backnet" peers) instead of each host needing its own path out. `tasks/main.yml` does two
things in order: it walks every host in the `all` group, collects each one's `backnet_addr` into
a fact named `all_backnets_csv`, then flips `net.ipv4.ip_forward` to `1` via the `sysctl` module.
`defaults/main.yml` pre-declares a `firewall_v4_group_rules` entry that references
`all_backnets_csv` — that reference only resolves once this role's own tasks have run and set the
fact, so a firewall-applying role consuming `firewall_v4_group_rules` must run after this one in
the play, not before. The role depends on `nexcess.server` (declared in `meta/main.yml`) and
targets EL 6/7 only; it has no handlers, templates, or variant task files beyond the two YAML
files below.

## File map

```
defaults/
  main.yml        # firewall_v4_group_rules default; templates against all_backnets_csv, a fact set by tasks/main.yml
meta/
  main.yml        # galaxy_info + dependency on nexcess.server; EL 6/7 only
tasks/
  main.yml        # sets all_backnets_csv, then enables net.ipv4.ip_forward via sysctl
README.md
```

## Commands

No CI workflow, `.ansible-lint`, `.yamllint`, or molecule scenario exists in this repo — there is
no automated build, test, or lint step to run. Verify a change manually:

```bash
# Syntax-check a play that includes this role
ansible-playbook --syntax-check play.yml

# Lint, if ansible-lint is installed locally (not enforced by CI here)
ansible-lint .
```

## Conventions

- `README.md` states the license as `MIT / BSD`; `meta/main.yml` says `MIT` and no `LICENSE`
  file exists in the repo. Likely an unedited `ansible-galaxy role init` placeholder rather than
  a real dual-license — confirm before relying on either.
- Tasks use legacy `key="value"` module-argument syntax (e.g. `sysctl_set="yes"`), matching the
  `min_ansible_version: "2.0"` pin in `meta/main.yml`. Match this style rather than switching to
  YAML-dict module arguments in the same file.
- `firewall_v4_group_rules` in `defaults/main.yml` is a hand-off variable, not a local firewall
  application — nothing in this repo consumes it. Whatever role does apply firewall rules must run
  after this role so `all_backnets_csv` is already set.
- Role name for Galaxy requirements is `nexcess.ip-forward` (see README's requirements snippet),
  not the repo name.

## See also

- [README.md](README.md) — install and usage
