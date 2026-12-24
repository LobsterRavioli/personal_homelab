# Personal Homelab

Homelab for certification practice and self-hosting.

## Hardware topology

```mermaid
flowchart TB
    internet(("Internet")) --- modem["TIM modem<br/>192.168.1.1"]
    modem --- switch["Switch"]
    switch --- k1["<b>kube-01</b> (control plane)<br/>ThinkPad T480<br/>8 threads, 16 GB RAM<br/>192.168.1.205"]
    switch --- k2["<b>kube-02</b> (worker)<br/>ThinkCentre M910q<br/>4 threads, 16 GB RAM<br/>192.168.1.201"]
    switch --- k3["<b>kube-03</b> (worker)<br/>ThinkCentre M910q<br/>4 threads, 16 GB RAM<br/>192.168.1.204"]
```

All nodes run Debian 13 with static IPs on `192.168.1.0/24`. kube-01 also hosts the KVM virtual machines of the labs.

## Software topology

The three nodes form a kubeadm cluster. All web traffic goes through Traefik, which picks the app by hostname.

```mermaid
flowchart LR
    internet(["Internet"]) --> tunnel["Cloudflare Tunnel"] --> traefik["Traefik"]
    lan(["Home network"]) --> traefik
    traefik --> public["<b>*.kubetom.dev</b><br/>FreshRSS<br/>openGym"]
    traefik --> home["<b>*.home.lan</b><br/>Argo CD<br/>FreshRSS<br/>Grafana<br/>Headlamp<br/>Pi-hole<br/>Sure"]
```

Behind the apps:

| Component | Role |
|-----------|------|
| Argo CD | Deploys everything in `infra/` from GitHub |
| Longhorn | Storage, replicated on kube-02 and kube-03 |
| MetalLB | LAN IPs for Traefik and Pi-hole |
| Pi-hole | Home DNS with ad blocking |
| Prometheus | Metrics and alerts, shown in Grafana |
| Sealed Secrets | Encrypted secrets in Git |

## Index

- [CKS lab](labs/cks/README.md)
- [RHCSA lab](labs/rhcsa/README.md)
