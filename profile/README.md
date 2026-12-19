<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/goharbormaster/harbormaster/main/assets/logos/logo-with-caption-512-dark.png">
    <img src="https://raw.githubusercontent.com/goharbormaster/harbormaster/main/assets/logos/logo-with-caption-512.png" width="240" alt="HarborMaster">
  </picture>
  <h1>HarborMaster (h10r)</h1>
  <p><strong>One helm for your whole fleet.</strong></p>
</div>

HarborMaster is a self-hosted Kubernetes control plane in a **single Go binary** —
embedded React UI, REST API, CLI, and job engine in one executable. No agent runs
inside your clusters: it provisions VMs through **drydock** plugins, bootstraps
nodes over SSH with kubeadm, delivers apps, and watches everything from one place.
A flexible plugin platform at its core: community drydocks provision on your
platform and barrelmen alert through your channels — swap or add either without
forking HarborMaster.

![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)
![Golang](https://img.shields.io/badge/golang-00ADD8?logo=go&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-326ce5?logo=kubernetes&logoColor=white)
![React](https://img.shields.io/badge/react-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/typescript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/tailwindcss-06B6D4?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/docker-2496ED?logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/helm-0F1689?logo=helm&logoColor=white)

## Highlights

- **Full cluster lifecycle** — create, import, deploy, power, clean, destroy, and
  grow/shrink clusters from the Web UI, REST API, or CLI; every operation is a
  tracked background job with logs and history.
- **Cluster blueprints** — save a complete cluster spec (drydock, pools,
  CNI/CRI/CSI, versions, app set) and start new clusters from it, review-first.
- **60 built-in apps** (Helm, Kustomize, manifests) with dependency intelligence,
  updates, and external Remote app repositories.
- **Day-2 operations** — in-place kubeadm upgrades guarded by Pluto scans, Trivy
  vulnerability scans, selectable CNI (Flannel, Calico, Cilium, Antrea,
  Kube-router), CRI (containerd, CRI-O, cri-dockerd) and storage (CSI from the
  catalog), deploy onto existing VMs, bare-metal host inventory.
- **Experimental node autoscaler** — placeholder-Pod demand scales drydock VM
  workers automatically; bare-metal hosts stay manual inventory.
- **Observability** — Monitoring dashboards, an authenticated Prometheus exporter
  at `/metrics`, and job-history JSON/CSV audit export.
- **HarborMaster-as-Code** — `export` / `plan` / `validate` / `apply` over a
  versioned `harbor.yaml` fleet spec with CI-friendly exit codes.
- **Quartermaster** — encrypted credential vault for SSH passwords and private
  keys, referenced by name and decrypted only at operation time.
- **One selected store** — settings, clusters, users, groups, jobs, domains,
  bare-metal hosts, and Quartermaster entries in JSON files by default or one
  PostgreSQL/MySQL backend.
- **Customizable everywhere** — four built-in theme families (Default, Phosphor,
  Neon Grid, Neon Sunset) × dark/light, runtime themes and language packs, a
  hidden web console, and kubectl-style CLI contexts.
- Runs on **Linux, macOS, and Windows** (amd64/arm64, drydock/barrelman plugins
  included for windows/arm64 too).

## Quickstart

```bash
docker run -d --name harbormaster -p 127.0.0.1:8080:8080 \
  -v harbormaster-data:/data \
  -e HARBORMASTER_AUTH_USERNAME=admin \
  -e HARBORMASTER_AUTH_PASSWORD='choose-a-long-password' \
  -e HARBORMASTER_QUARTERMASTER_KEY="$(openssl rand -hex 32)" \
  ghcr.io/goharbormaster/harbormaster:latest \
  serve --data-dir /data

# UI/API: http://127.0.0.1:8080
```

Then register your first cluster — import a kubeconfig, connect via OIDC, or
create one with a drydock plugin. See
[INSTALL.md](https://github.com/goharbormaster/harbormaster/blob/main/INSTALL.md)
for systemd, Compose, Helm, and macOS/Windows workstation setups.

## Plugins

**Drydocks** (provisioning, `.hdp`): [vmware-workstation](https://github.com/goharbormaster/drydock-vmware-workstation)
· [proxmox](https://github.com/goharbormaster/drydock-proxmox)
· [hetzner](https://github.com/goharbormaster/drydock-hetzner)
· [vsphere](https://github.com/goharbormaster/drydock-vsphere)
· [ec2](https://github.com/goharbormaster/drydock-ec2)
· [openstack](https://github.com/goharbormaster/drydock-openstack)
· [incus](https://github.com/goharbormaster/drydock-incus)
· [libvirt](https://github.com/goharbormaster/drydock-libvirt)
· [docker](https://github.com/goharbormaster/drydock-docker)
· [kubevirt](https://github.com/goharbormaster/drydock-kubevirt)
· [mock](https://github.com/goharbormaster/drydock-mock)

**Barrelmen** (alerting, `.hbp`): [telegram](https://github.com/goharbormaster/barrelman-telegram)
· [email](https://github.com/goharbormaster/barrelman-email)
· [webhook](https://github.com/goharbormaster/barrelman-webhook)
· [discord](https://github.com/goharbormaster/barrelman-discord)
· [slack](https://github.com/goharbormaster/barrelman-slack)

Install any of them with one command:

```bash
harbormaster drydock install goharbormaster/drydock-vmware-workstation
harbormaster barrelman install goharbormaster/barrelman-telegram
```

Write your own against the public SDK — start from
[drydock-template](https://github.com/goharbormaster/drydock-template) or
[barrelmen-template](https://github.com/goharbormaster/barrelmen-template).

## Repositories

- [harbormaster](https://github.com/goharbormaster/harbormaster) — the control plane (1.x “Maiden Voyage” line)
- [goharbormaster.github.io](https://github.com/goharbormaster/goharbormaster.github.io) — project website
- `drydock-*` / `barrelman-*` — plugin repositories (above)
- `drydock-template` / `barrelmen-template` — plugin scaffolding

## Documentation & license

Full documentation ships in the
[main repository](https://github.com/goharbormaster/harbormaster/tree/main/docs)
and is readable in-app (Documentation view). HarborMaster is free and
open-source software under the **Apache-2.0** license — no account and no
per-seat gate between you and any core feature.

<div align="center"><sub>Fleets you run yourself, one helm.</sub></div>
