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

The three nodes form a kubeadm cluster with Flannel as the pod network.

```mermaid
flowchart TB
    visitor(["Internet user"]) -->|"*.kubetom.dev"| cf["Cloudflare"]
    lan(["Home device"]) -->|"*.home.lan"| traefik
    lan -->|"DNS, 192.168.1.241"| pihole
    github["GitHub<br/>main branch"]

    subgraph cluster["Kubernetes cluster"]
        cloudflared["cloudflared"] --> traefik["Traefik gateway<br/>192.168.1.240"]
        subgraph public["Public apps"]
            opengym["openGym"]
            joke["Joke page"]
        end
        subgraph home["Home only"]
            pihole["Pi-hole"]
            grafana["Grafana"]
            headlamp["Headlamp"]
            argocd["Argo CD"]
        end
        traefik --> public
        traefik -->|"web UIs"| home
        grafana --> prometheus["Prometheus"]
        opengym --> longhorn[("Longhorn<br/>2 replicas")]
        pihole --> longhorn
        prometheus --> longhorn
    end

    cf -->|"tunnel"| cloudflared
    argocd -.->|"reads infra/ and values/"| github
```

| Component | Role |
|-----------|------|
| Argo CD | Deploys the apps in `infra/` from GitHub |
| Traefik | Routes HTTPS traffic by hostname (Gateway API) |
| MetalLB | Gives LAN IPs to Traefik and Pi-hole (`192.168.1.240-254`) |
| cloudflared | Connects the cluster to Cloudflare for the public apps |
| Longhorn | Replicates volumes on kube-02 and kube-03 |
| Sealed Secrets | Decrypts the secrets stored encrypted in Git |
| Pi-hole | DNS with ad blocking, resolves `*.home.lan` |
| kube-prometheus-stack | Metrics, alerts and Grafana dashboards |
| metrics-server | CPU and memory usage for `kubectl top` |
| Headlamp | Read-only web UI for the cluster |

## Index

- [CKS lab](labs/cks/README.md)
- [RHCSA lab](labs/rhcsa/README.md)
