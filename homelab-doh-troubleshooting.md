# AdGuard DoH Troubleshooting & Fix

## Problem
DNS-over-HTTPS (DoH) not working on iPhone cellular (5G) after cluster rebuild.
- ✅ DoH worked on home WiFi
- ❌ DoH failed on cellular (5G)
- ❌ `dns.<YOUR_DOMAIN>` unreachable on cellular
- ❌ `pihole.<YOUR_DOMAIN>` returning 404/502

---

## Cluster Architecture
| Node | Role |
|------|------|
| pi5-1 | control-plane, AdGuard (hostNetwork) |
| pi5-0 | worker |
| pi4 | worker |
| rock64 | worker |

---

## Tunnel Architecture
| Tunnel | Purpose |
|--------|---------|
| homelab | AdGuard DoH (systemd cloudflared on pi5-1) |
| doh-tunnel | All K8s apps via ingress controller |

---

## Root Cause

AdGuard Home runs as a Kubernetes StatefulSet with `hostNetwork: true` on **pi5-1**.

With `hostNetwork: true`, AdGuard binds directly to pi5-1's network interfaces. This means:
- AdGuard **only accepts HTTP connections from the same host** (pi5-1)
- Requests from other nodes (rock64, pi5-0, pi4) get `404 page not found`
- The `controlled-cloudflared-connector` pod was scheduled on **rock64**
- rock64 → AdGuard on pi5-1 → 404 (cross-node request rejected)

### Why WiFi worked but cellular didn't
- On home WiFi, iOS DoH profile used Cloudflare proxy IPs directly
- On cellular, carrier blocked direct IP connections (TLS error on raw IPs)
- The DoH endpoint was broken regardless — cellular just exposed it more clearly

### Timeline of what went wrong during cluster rebuild
1. Cluster rebuilt from single Pi to 4-node K3s
2. Ingress controller reinstalled pointing to homelab tunnel (not doh-tunnel)
3. `controlled-cloudflared-connector` scheduled randomly across nodes
4. Connector landed on rock64 → AdGuard rejected all requests
5. API config in Cloudflare dashboard overrode local ConfigMap config
6. Multiple cloudflared instances fighting for same tunnel

---

## The Fix

### Move cloudflared connector to pi5-1 (same node as AdGuard)

```bash
# homelab namespace connector
kubectl patch deployment controlled-cloudflared-connector -n homelab \
  --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/nodeSelector","value":{"kubernetes.io/hostname":"pi5-1"}}]'

# cloudflare-tunnel-ingress-controller namespace connector
kubectl patch deployment controlled-cloudflared-connector \
  -n cloudflare-tunnel-ingress-controller \
  --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/nodeSelector","value":{"kubernetes.io/hostname":"pi5-1"}}]'
```

### Verify connectors are on pi5-1
```bash
kubectl get pods -n homelab -o wide | grep controlled-cloudflared
kubectl get pods -n cloudflare-tunnel-ingress-controller -o wide | grep controlled-cloudflared
```

Both should show `pi5-1` in the NODE column.

---

## Working Architecture

```
iPhone (cellular/WiFi)
    ↓ HTTPS
Cloudflare Edge (TLS termination)
    ↓ QUIC/HTTP2
doh-tunnel
    ↓
controlled-cloudflared-connector pod (pi5-1)
    ↓ HTTP to localhost
AdGuard Home port 80 (pi5-1 hostNetwork)
    ↓
DoH Response ✅
```

---

## K8s Ingress Configuration

### dns.<YOUR_DOMAIN> (DoH endpoint)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: adguard-ingress
  namespace: homelab
  annotations:
    strrl.dev/cloudflare-tunnel-enabled: "true"
spec:
  ingressClassName: cloudflare-tunnel
  rules:
  - host: dns.<YOUR_DOMAIN>
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: adguardhome
            port:
              number: 80   # HTTP port, NOT 443 (TLS handled by Cloudflare)
```

### adguard.<YOUR_DOMAIN> and pihole.<YOUR_DOMAIN> (Admin UI)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: adguard-ui-ingress
  namespace: homelab
  annotations:
    strrl.dev/cloudflare-tunnel-enabled: "true"
spec:
  ingressClassName: cloudflare-tunnel
  rules:
  - host: adguard.<YOUR_DOMAIN>
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: adguardhome
            port:
              number: 80
  - host: pihole.<YOUR_DOMAIN>
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: adguardhome
            port:
              number: 80
```

---

## AdGuard Configuration (Critical Settings)

```yaml
# /opt/adguard/conf/AdGuardHome.yaml on pi5-1
http:
  doh:
    routes:
      - GET /dns-query
      - POST /dns-query
      - GET /dns-query/{ClientID}
      - POST /dns-query/{ClientID}
    insecure_enabled: true   # Allow DoH on HTTP port
  address: 0.0.0.0:80

tls:
  enabled: true
  server_name: dns.<YOUR_DOMAIN>
  port_https: 443
  port_dns_over_tls: 853

dns:
  trusted_proxies:
    - 127.0.0.0/8
    - ::1/128
    - 10.42.0.0/16   # K3s pod network
    - 10.43.0.0/16   # K3s service network
    - 0.0.0.0/0      # Allow all (Cloudflare tunnel)
```

---

## iOS DoH Profile

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>PayloadContent</key>
    <array>
        <dict>
            <key>DNSSettings</key>
            <dict>
                <key>DNSProtocol</key>
                <string>HTTPS</string>
                <key>ServerAddresses</key>
                <array>
                    <string>1.1.1.1</string>
                    <string>8.8.8.8</string>
                </array>
                <key>ServerURL</key>
                <string>https://dns.<YOUR_DOMAIN>/dns-query</string>
            </dict>
            <key>PayloadType</key>
            <string>com.apple.dnsSettings.managed</string>
        </dict>
    </array>
    <key>PayloadType</key>
    <string>Configuration</string>
</dict>
</plist>
```

---

## Cloudflare Tunnel Ingress Controller Setup

### Helm values (cloudflare-tunnel-ingress-controller namespace)
```yaml
cloudflare:
  accountId: <CF_ACCOUNT_ID>        # store in Vault: secret/homelab/cloudflare
  apiToken: <CF_API_TOKEN>          # store in Vault: secret/homelab/cloudflare
  tunnelId: <HOMELAB_TUNNEL_ID>     # store in Vault: secret/homelab/cloudflare
  tunnelName: homelab
```

### Critical: Secret must have correct tunnel name
```bash
kubectl get secret cloudflare-api \
  -n cloudflare-tunnel-ingress-controller \
  -o jsonpath='{.data.cloudflare-tunnel-name}' | base64 -d
# Should output: homelab
```

---

## Lessons Learned

1. **AdGuard + hostNetwork = same-node only**: Any pod accessing AdGuard must run on the same node
2. **API config overrides ConfigMap**: Cloudflare dashboard tunnel config always wins over local ConfigMap
3. **Two tunnel setup**: Keep homelab tunnel for AdGuard/DoH, doh-tunnel for K8s apps
4. **Connector placement is critical**: Always pin `controlled-cloudflared-connector` to pi5-1
5. **AdGuard DoH on HTTP port 80**: Cloudflare handles TLS — AdGuard serves DoH on HTTP, not HTTPS
6. **AdGuard HTTPS port 443 returns 404 for DoH**: v0.107.78 behavior — use port 80 for DoH via tunnel
7. **Carrier blocking**: Indian carriers block direct IP connections — use hostname-based profiles
8. **curl GET JSON doesn't test DoH**: Use POST with binary DNS wire format to properly test AdGuard DoH

---

## Quick Diagnostic Commands

```bash
# Check connector node placement (MUST be pi5-1)
kubectl get pods -n homelab -o wide | grep controlled-cloudflared
kubectl get pods -n cloudflare-tunnel-ingress-controller -o wide | grep controlled-cloudflared

# Test DoH endpoint
python3 -c "
query = bytes([0x00,0x01,0x01,0x00,0x00,0x01,0x00,0x00,0x00,0x00,0x00,0x00,
               0x06,0x67,0x6f,0x6f,0x67,0x6c,0x65,0x03,0x63,0x6f,0x6d,0x00,
               0x00,0x01,0x00,0x01])
open('/tmp/dns-query.bin','wb').write(query)
"
curl -s -X POST "https://dns.<YOUR_DOMAIN>/dns-query" \
  -H "Content-Type: application/dns-message" \
  -H "Accept: application/dns-message" \
  --data-binary @/tmp/dns-query.bin | od -An -tx1 | head -3
# Good response starts with: 00 01 81 80 ...

# Check AdGuard logs
kubectl logs -n homelab adguardhome-0 --tail=20

# Check AdGuard TLS is enabled
ssh pi@pi5one "sudo grep 'enabled' /opt/adguard/conf/AdGuardHome.yaml | head -3"

# Check ingresses
kubectl get ingress -n homelab | grep adguard

# Check tunnel connections (should show only 1 client for homelab tunnel)
# Use CF API with credentials stored in Vault
```

---

## If DoH Breaks Again - Checklist

- [ ] Are both connectors on pi5-1?
  ```bash
  kubectl get pods -A -o wide | grep controlled-cloudflared
  ```
- [ ] Is AdGuard running?
  ```bash
  kubectl get pods -n homelab | grep adguard
  ```
- [ ] Is AdGuard TLS enabled?
  ```bash
  ssh pi@pi5one "sudo grep -A3 'tls:' /opt/adguard/conf/AdGuardHome.yaml"
  ```
- [ ] Does `dns.<YOUR_DOMAIN>` have a DNS record?
  ```bash
  nslookup dns.<YOUR_DOMAIN> 1.1.1.1
  ```
- [ ] Is the ingress correct?
  ```bash
  kubectl get ingress -n homelab | grep adguard
  ```
- [ ] Test DoH directly with binary POST (not curl GET)
- [ ] Check if multiple cloudflared instances are running on same tunnel
  ```bash
  kubectl get pods -A | grep cloudflared
  ```
- [ ] Check Cloudflare dashboard — tunnel API config overriding local config?

---

## Security Recommendations

- Store all Cloudflare credentials in **HashiCorp Vault** (`secret/homelab/cloudflare`)
- Use **Cloudflare Zero Trust Access** to protect admin UIs (adguard, vault, n8n, awx)
- Leave `dns.<YOUR_DOMAIN>` open (DoH requires no auth)
- Rotate CF API token periodically and update in Vault + K8s secrets
- Never commit credentials to Git — use ESO (External Secrets Operator) to sync from Vault
