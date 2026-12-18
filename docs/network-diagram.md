# Network diagram

Replace with an exported diagram (draw.io / Excalidraw) saved in `docs/diagrams/`.

```mermaid
flowchart LR
  Internet((Internet)) -->|UDP 51820| Router
  Internet -->|TCP 22 honeypot| Router
  Router --> Pi[Raspberry Pi 5]
  Router -. mirror port .-> Switch[Managed switch] -.-> Pi
  subgraph Pi[Raspberry Pi 5 - Docker]
    WG[WireGuard]
    PH[Pi-hole + Unbound]
    UK[Uptime Kuma]
    CW[Cowrie honeypot]
    SIEM[Loki + Grafana]
    SUR[Suricata]
    NT[ntfy]
  end
  Laptop[Laptop at college] -->|VPN tunnel| WG
  Phone -->|VPN tunnel| WG
  CW --> SIEM
  SUR --> SIEM
  PH --> SIEM
  SIEM --> NT --> Phone
```

| Host / service | IP | Port | Exposed to |
|---|---|---|---|
| WireGuard | | 51820/udp | Internet |
| Cowrie | | 2222 | Internet (via forward) |
| Pi-hole admin | | 8080 | VPN/LAN |
| Uptime Kuma | | 3001 | VPN/LAN |
| Grafana | | 3000 | VPN/LAN |
| ntfy | | 8081 | VPN/LAN |
