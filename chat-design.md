# Design för WebRTC-chattjänst med Matrix/Element och Jitsi

```mermaid
flowchart TB
  %% ================= Clients / Internet =================
  User["WebRTC Client (Browser/Mobile)"] -->|"HTTPS/WSS 443 TCP"| Host443TCP["RHEL9 VM :443/TCP"]
  User -->|"DTLS/TURN 443 UDP (optional)"| Host443UDP["RHEL9 VM :443/UDP"]

  %% ================= Host & Podman =================
  subgraph HOST["Host VM: RHEL 9"]
    direction TB

    %% Host listeners published (443 only)
    Host443TCP -- published --> Nginx
    Host443UDP -- published --> Coturn

    subgraph NET["Podman network: svc-net (bridge, internal)"]
      direction LR
      Nginx["nginx reverse proxy (HTTP + stream)"]
      Element["element-web"]
      Synapse["Synapse (Matrix HS)"]

      subgraph JITSI["Jitsi stack"]
        direction LR
        JWeb["Jitsi Web"]
        Prosody["Prosody (XMPP)"]
        Jicofo["Jicofo"]
        JVB["Jitsi Videobridge"]
      end

      Coturn["coturn (TURN/TURN-TLS)"]

      %% ---------- Nginx HTTP(S) reverse proxy (internal) ----------
      Nginx -->|/_matrix -> 8008/8448| Synapse
      Nginx -->|/ -> 80| Element
      Nginx -->|/jitsi -> 80/443| JWeb

      %% ---------- Nginx STREAM (TCP) routing to TURN ----------
      Nginx -->|SNI turn.example.com 443->5349| Coturn

      %% ---------- Matrix app flow ----------
      Element -->|via Nginx /_matrix| Synapse

      %% ---------- Jitsi control/signaling (internal) ----------
      JWeb -->|Auth/Config| Prosody
      Jicofo -->|XMPP 5222| Prosody
      JVB -->|COLIBRI/XMPP 5347| Prosody
      Jicofo <-->|Conference control| JVB
      JWeb -->|WS/HTTPS| JVB

      %% ---------- Media via TURN (443-only) ----------
      User ==> |TURN over TLS TCP 443| Coturn
      User ==> |TURN over DTLS UDP 443| Coturn
      Coturn <-->|Relay UDP 10000 internal| JVB

      %% (Optional) Federation via Nginx
      Synapse -. federation 8448 via Nginx .-> Nginx
    end
  end
```
