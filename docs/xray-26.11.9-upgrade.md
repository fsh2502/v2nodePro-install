# Xray 26.11.9 upgrade

This build uses upstream Xray v26.11.9 through the fork commit
[fsh2502/Xray-core@a72699133aee](https://github.com/fsh2502/Xray-core/tree/a72699133aee)
(fsh2502/Xray-core#2). The fork keeps this project's AnyTLS, TUIC/singquic
and Shadowsocks extensions. Tests, containers and release builds use
Go 1.27.4 with `GOEXPERIMENT=jsonv2`.

## Changes in this project

- Move the node extensions from Xray v26.7.28 to v26.11.9.
- Upstream removed error severities (XTLS/Xray-core#6796). AnyTLS, the TUIC
  listener and the FakeDNS sniffer now return plain wrapped errors.
- Upstream removed the sing dependencies and most of `common/singbridge`
  (XTLS/Xray-core#6831). The fork restores only the parts TUIC still uses.
- Raise the Go version from 1.26.5 to 1.27.4. v26.11.9 requires Go 1.27,
  and XTLS Vision expects 1.27.3 or later (XTLS/Xray-core#7176).

Panel behaviour is unchanged: user, traffic, online-user and certificate
reporting use the same API as v0.3.7.

## Upstream changes that affect nodes

- REALITY library updates and XTLS Vision fixes, including suppressing an
  extra CloseNotify after the switch to direct copy.
- An inbound that fails to start is closed and removed instead of being left
  half-started (XTLS/Xray-core#7223).
- MPTCP is disabled by default on listeners (XTLS/Xray-core#7291).
- TLS clients, which on a node means its outbounds, use Xray's built-in root
  CAs by default instead of the operating system's (XTLS/Xray-core#7105).
- Client fingerprints and the new XDRIVE, MASQUE, XDNS and Lua features
  mostly affect clients. Nodes do not enable them unless a custom
  configuration does.

## Migration checks

1. Back up the deployed binary, `/etc/v2node/config.json`, any custom
   outbound/route files and the certificate/key files. To roll back, run
   `v2node update v0.3.7`, or restore the backup.
2. Review custom outbound and route JSON for options that upstream renamed
   or removed:
   - Freedom `finalRules`: `blockDelay` is now `delay` (XTLS/Xray-core#7329).
   - WireGuard outbound: `remoteDNS`'s `local` mode and `domainStrategy` are
     removed (XTLS/Xray-core#6771).
   - FakeDNS: the default IPv6 pool is now `2001:2::/48` (XTLS/Xray-core#6815).
   - XDNS finalmask: `name` is now `names`, and `type` + `addr` are now
     `addrs` (XTLS/Xray-core#7090).
3. Test on one node first. `v2node version` must report
   `Xray Core: 26.11.9`. Check Hiddify, Happ, v2rayNG, Shadowrocket and
   Clash/mihomo against each node type in use (VLESS Reality, Trojan TLS,
   Shadowsocks, AnyTLS, TUIC). On the panel, check user updates, device
   limits, upload/download accounting, online users and certificate reports.
4. REALITY keeps the explicit `min_client_ver` of `1.0.0` that v2nodePro
   sends, so sing-box based clients such as Hiddify are still accepted.
5. Keep certificate paths and contents across the upgrade. Self-signed nodes
   still depend on the reported SPKI pin, so a node that stops reporting its
   certificate stops working for pinned clients.

The upgrade does not restart production nodes by itself. Update the other
nodes only after the test node has run cleanly for a day or two.

## Validation

The fork and v2nodePro were built and tested on Windows with Go 1.27.0, and
in CI on Ubuntu and Windows with Go 1.27.4:

```sh
GOEXPERIMENT=jsonv2 go test -timeout 5m ./...
GOEXPERIMENT=jsonv2 go build ./...
```

Cross builds for `linux/amd64` and `linux/arm64` succeed. The binary starts
and reports `Xray Core: 26.11.9`. The Docker image builds for
`linux/amd64` and `linux/arm64`. Real client traffic still needs the
single-node check above. Unit and integration tests do not establish
production client behaviour.
