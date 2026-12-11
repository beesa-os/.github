# AGENTS.md — BeeSa Ecosystem `.github`

## Infrastruktur Build (Wajib)

**Marker:** `BEESA-INFRA-REQUIRED`

- Semua infrastruktur build, container, CI/CD, deployment, test infrastructure, reverse proxy, DNS/domain, port, environment, health, monitoring, secrets references, scripts wajib melalui `beesa-infra`.
- Jangan membuat/memperluas infra lokal; hanya migration/removal/thin wrapper + persetujuan. Build/run/test/deploy `beesa-infra`. No secrets. Existing `.github` org profile + CI references preserve; conflicts reconcile.

## Container + Service Naming (Wajib)

**Marker:** `BEESA-NAMING-REQUIRED`

- Nama baru container/service `<repo>-<service>[-<flavor>][-<env>][-<n>]`; `repo=beesa-*`; `service`; optional `flavor`,`env`,`n`. Lowercase hyphen DNS max 63.
- `flavor`, BeeSa POS `toko`,`farma`,`resto`. `env` `dev`,`test`,`staging`,`prod`. No `_`,`.`,`/`,space,`beesa-beesa`,`latest`,`tmp`,`old`,`new`,`backup`,`copy`,`final`,`v2`,random.
- Compose `service`, `container_name`, rendered `name`, `rendered.service`, `rendered.container_name`, actual `docker inspect`, `container_name=name`. Registry `service` peran + `rendered.service`. Container name != `domain`.
- Conflict `name`,`container_name`,`domain`,`(server,container_name)`,`(server,protocol,host_port)`. `host_port`,`container_port` `1..65535`. Existing + legacy tidak di-rename. Lihat `beesa-infra/docs/naming-conventions.md`. No secrets.
