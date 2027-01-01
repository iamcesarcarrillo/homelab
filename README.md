# Home Lab

A self-hosted home server I built and run to practice Linux administration, Docker, and secure remote access.

## Hardware & OS

| | |
|---|---|
| **Machine** | Acer Aspire 16 (A16-51GM) laptop repurposed as a server |
| **CPU / GPU** | Intel Core 7 150U, NVIDIA GeForce RTX 2050 |
| **RAM** | 14 GiB available to the OS |
| **OS** | Ubuntu 26.04 LTS (Linux kernel 7.0) |
| **Remote access** | Tailscale (no router port forwarding; nothing exposed to the public internet) |

## Services

### Sure - self-hosted personal finance app

[Sure](https://github.com/we-promise/sure) is an open-source personal finance app (a community fork of Maybe Finance). I run it as a multi-container Docker Compose stack:

```
                 Tailscale (remote access)
                          |
                          v
   +---------------- Docker Compose: sure ----------------+
   |                                                      |
   |   web (Rails / Puma, port 3000) <--+                 |
   |         |                          |                 |
   |         v                          |                 |
   |   db (PostgreSQL 16) <-------- worker (Sidekiq)      |
   |         ^                          |                 |
   |         |                          v                 |
   |         +------------------- redis (job queue/cache) |
   +------------------------------------------------------+
```

| Container | Image | Role |
|---|---|---|
| `web` | `ghcr.io/we-promise/sure:stable` | Web application, published on port 3000 |
| `worker` | `ghcr.io/we-promise/sure:stable` | Background jobs (Sidekiq) |
| `db` | `postgres:16` | Application database |
| `redis` | `redis:latest` | Job queue and cache |

All four containers share a private Docker bridge network (`sure_net`) and reach each other by service name (`db`, `redis`). Only the web UI is published to the host. Health checks on PostgreSQL and Redis make `web` and `worker` wait until their dependencies are ready, and data persists in named volumes. An opt-in `backup` service (Compose profile) is defined but not yet enabled.

Config: [`sure/compose.yml`](sure/compose.yml), based on the upstream example. Secrets live in a local `.env` file that is **not** committed (see [`sure/.env.example`](sure/.env.example)). I removed the upstream fallback values for the database password and Rails secret, so the stack refuses to start without real ones.

## What I learned

- Deploying and running a multi-service application with Docker Compose (web app, background worker, database, cache)
- How containers on a shared Compose network reach each other by service name, and how health checks control startup order
- Keeping secrets out of version control with `.env` files
- Administering a headless Ubuntu server
- Setting up secure remote access with Tailscale instead of opening ports on my router
- Rotating secrets on a live stack: I found my install was still using the upstream example's public default database password and Rails secret, backed up the database, generated new secrets, changed the PostgreSQL role password, and debugged the resulting `password authentication failed` restart loop from the container logs
- Recovering from a failed kernel upgrade (`7.0.0-48-generic`) that dropped to `(initramfs)`: booted into fallback kernel `7.0.0-38-generic`, audited `/usr/share/initramfs-tools/hooks/` with `dpkg -S` to remove orphaned hooks (`casper`, `mdadm`, `btrfs`, `xfs`), rebuilt the `initrd` image, and updated GRUB

## Troubleshooting

- [Ubuntu `(initramfs)` boot failure after kernel `7.0.0-48-generic` update](troubleshooting/initramfs-boot-failure.md) — Diagnosing and clearing orphaned `initramfs-tools` hook scripts blocking `mkinitramfs`


## Roadmap

- [ ] Enable the `backup` profile: scheduled PostgreSQL dumps copied off the server with rclone
- [ ] Update process for container images
- [ ] Pin `redis` to a specific version instead of `latest`
- [ ] Give the app a dedicated least-privilege database user instead of the `postgres` superuser
- [ ] Enable ActiveRecord encryption for sensitive fields at rest
- [ ] Container and host monitoring
