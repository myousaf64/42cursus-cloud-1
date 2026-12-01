# Automated application deployment

One Ansible run turns a fresh Ubuntu server into a TLS-secured WordPress stack.

## Technical details

42 Abu Dhabi project: **Cloud-1**.

An automated deployment of the Inception stack: WordPress, phpMyAdmin
and MariaDB, each in its own container, behind nginx, on a fresh
Ubuntu 22.04 server, installed by Ansible from nothing.

## What runs where

| Container | Image | Reachable from |
|---|---|---|
| `cloud1-nginx` | `nginx:1.27-alpine` | the internet, ports 80 and 443 |
| `cloud1-wordpress` | `wordpress:6.6-php8.3-fpm-alpine` | nginx only |
| `cloud1-phpmyadmin` | `phpmyadmin:5.2-apache` | nginx only |
| `cloud1-mariadb` | `mariadb:11.4` | the other containers only |

MariaDB sits on a Docker network marked `internal`, so it has no route
to the internet and publishes no port. The only way in is through
nginx.

## Which URL goes where

| Address | Site |
|---|---|
| `http://<domain>/` | 301 to https |
| `https://<domain>/` | WordPress |
| `https://pma.<domain>/` | phpMyAdmin |
| any other name | the connection is closed |

Both names need a DNS record pointing at the server.

## Deploy

```sh
ansible-galaxy collection install -r requirements.yml
cp inventory/hosts.ini.example inventory/hosts.ini   # your servers
$EDITOR group_vars/all/vars.yml                      # your domain
ansible-vault edit group_vars/all/vault.yml          # your passwords
ansible-playbook site.yml --ask-vault-pass
```

Adding a second line to `inventory/hosts.ini` deploys the same site to
a second server in the same run.

The playbook assumes nothing but Ubuntu 22.04, an SSH daemon and
Python. It installs Docker, the firewall and everything else itself.
Running it twice changes nothing the second time.

## The roles, in the order they run

| Role | What it does |
|---|---|
| `common` | packages, and a firewall that allows only 22, 80 and 443 |
| `docker` | the Docker repository, the engine and the compose plugin |
| `tls` | a self-signed certificate, so nginx can start at all |
| `app` | the compose file, the secrets, the stack, a systemd unit |
| `certbot` | the real certificate, once nginx can answer the challenge |

The order is forced by a loop: Let's Encrypt only hands out a
certificate to a server that already answers on port 80, and nginx
only starts if it already has a certificate. The `tls` role breaks the
loop with a self-signed one, and `certbot` replaces it afterwards.

## Certificates

`cloud1_use_letsencrypt` is `false` by default, which leaves the
self-signed certificate in place: the site is on https from the first
minute, with a browser warning. Set it to `true`, with a real domain
and `cloud1_letsencrypt_email`, and the `certbot` role fetches a real
certificate and installs a renewal hook that copies each renewal into
place and reloads nginx.

## Secrets

No password is written anywhere in this repository. They live in
`group_vars/all/vault.yml`, encrypted with `ansible-vault`, and the
playbook renders them into `/opt/cloud1/.env` on the server, readable
by root alone. The vault password file, `.vault_pass`, is never
committed.

## After a reboot

`restart: unless-stopped` on every container, plus a `cloud1.service`
systemd unit, bring the stack back. The database and the WordPress
files live in named Docker volumes, so articles, accounts and uploads
survive.

## What was tested, and what was not

Verified on an Ubuntu 22.04 target with systemd and sshd:

* the playbook runs from nothing to a serving site
* a second run reports zero changes
* `ufw` ends up with 22, 80 and 443 open and nothing else
* WordPress and phpMyAdmin both answer over TLS, on their own names
* an unknown host name gets no answer
* MariaDB cannot be reached from outside the server
* after a reboot every container comes back on its own

Not verified: a real cloud instance, a real domain name and a real
Let's Encrypt certificate. Those need a paid virtual machine and a DNS
record.

## Use of AI

The subject asks for this to be stated. The code in this repository
was written with an AI assistant. Every design decision above, the
network layout, the role order, the certificate bootstrap and the way
the secrets are handled, was reviewed and is defended by the author.
