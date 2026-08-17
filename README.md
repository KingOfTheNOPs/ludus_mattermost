# Ansible Role: Ludus Mattermost

An Ansible role for [Ludus](https://ludus.cloud) that installs Mattermost Team
Edition on an Ubuntu server. It installs and configures PostgreSQL, Mattermost,
systemd, and an NGINX reverse proxy.

The implementation was inspired by
[`tjtoml/ansible-role-mattermost`](https://github.com/tjtoml/ansible-role-mattermost),
but has been rewritten for supported Ubuntu and Mattermost releases.

> [!WARNING]
> The default configuration serves Mattermost over plain HTTP. This is suitable
> for an isolated Ludus lab network. Configure TLS before exposing it to any
> untrusted network.

## Requirements

- Ubuntu 22.04 or 24.04 (64-bit x86)
- Ansible 2.15 or newer
- `community.postgresql` collection
- Internet access from the Ludus host for the checksum-pinned Mattermost archive

Install the collection manually when developing outside Ludus:

```shell
ansible-galaxy collection install -r requirements.yml
```

## Role Variables

The most commonly changed variables are shown below. See
[`defaults/main.yml`](defaults/main.yml) for the complete list.

```yaml
ludus_mattermost_version: "11.9.0"
ludus_mattermost_site_url: "http://{{ ansible_host | default(ansible_default_ipv4.address) }}"
ludus_mattermost_listen_address: ":8065"
ludus_mattermost_database_name: mattermost
ludus_mattermost_database_user: mmuser

# Empty means generate a 48-character password once and retain it on the VM.
ludus_mattermost_database_password: ""

ludus_mattermost_nginx_enabled: true
ludus_mattermost_nginx_listen_port: 80
ludus_mattermost_nginx_server_name: "_"

# Teams are required when users are declared.
ludus_mattermost_teams:
  - name: ludus
    display_name: Ludus
    private: true

# Password, Mattermost role, and at least one team membership are required.
ludus_mattermost_users:
  - username: andrew
    password: password
    mattermost_role: system_admin
    teams:
      - name: ludus
        role: team_admin
  - username: elastic
    password: password
    mattermost_role: system_user
    teams:
      - name: ludus
        role: team_user
```

User entries also support `email`, `first_name`, `last_name`, `nickname`,
and `email_verified`. `mattermost_role` must be `system_user` or
`system_admin`. Each entry in `teams` must reference a team declared in
`ludus_mattermost_teams` and set `role` to `team_user` or `team_admin`.
When `email` is omitted, the role uses `<username>@mattermost.local`.

Users and teams are created only when absent. Existing passwords are not
modified, while declared system and team roles are reconciled on every run.
The role does not remove undeclared users, teams, or memberships. Set
`ludus_mattermost_verify_user_logins: true` to test each declared credential
through the NGINX login endpoint during deployment. When users are declared,
at least one must have `mattermost_role: system_admin`; the role uses that
account in a short-lived localhost API session to reconcile team roles, then
logs it out.

## Example Playbook

```yaml
---
- name: Install Mattermost
  hosts: mattermost_hosts
  roles:
    - ludus-role-mattermost
  vars:
    ludus_mattermost_site_url: http://10.2.99.30
```

## Example Ludus Range Config

```yaml
ludus:
  - vm_name: "{{ range_id }}-mattermost"
    hostname: "{{ range_id }}-mattermost"
    template: ubuntu-22.04-x64-server-template
    vlan: 99
    ip_last_octet: 30
    ram_gb: 4
    cpus: 2
    linux: true
    roles:
      - ludus-role-mattermost
    role_vars:
      ludus_mattermost_site_url: http://10.2.99.30
      ludus_mattermost_teams:
        - name: ludus
          display_name: Ludus
          private: true
      ludus_mattermost_users:
        - username: andrew
          password: password
          mattermost_role: system_admin
          teams:
            - name: ludus
              role: team_admin
        - username: elastic
          password: password
          mattermost_role: system_user
          teams:
            - name: ludus
              role: team_user
```

After deployment, browse to `http://10.2.99.30` and sign in with a declared
account. The role creates the accounts and their team memberships.

## Upgrade Behavior

Set `ludus_mattermost_version`, `ludus_mattermost_download_url`, and
`ludus_mattermost_download_checksum` to a matching release. Each version is
unpacked into its own release directory and `/opt/mattermost` is switched to the
selected release. Database, uploaded files, configuration, plugins, and logs
remain in persistent directories.

## License

MIT

## Author Information

Created by Andrew Gomez for [Ludus](https://ludus.cloud/).
