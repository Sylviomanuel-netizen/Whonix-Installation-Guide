# Architecture and limitations

```mermaid
flowchart LR
 W[Whonix Workstation] --> I[Isolated virtual network]
 I --> G[Whonix Gateway]
 G --> T[Tor network]
 T --> N[Internet]
```

Gateway handles Tor connectivity; Workstation hosts user applications. Preserve the official VM networking configuration. A compromised host can undermine both guests. Tor does not eliminate account correlation, metadata or all traffic analysis. Visit https://www.whonix.org/wiki/Documentation for the upstream threat model and limitations.
