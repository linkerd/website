---
title: PROXY Protocol
description:
  Linkerd proxies can send the client address and identity to the application in
  a PROXY protocol v2 header.
---

Linkerd proxies can be configured to send a
[PROXY protocol v2](https://www.haproxy.org/download/3.5/doc/proxy-protocol.txt)
header to the application on inbound connections. The header contains the
client's address and, if the client is meshed, the client's
[mTLS identity](automatic-mtls/).

Without this header, all inbound connections reach the application from the
proxy, and the application does not know who the client is. For HTTP traffic,
the proxy gives the client identity to the application in the `l5d-client-id`
request header. The PROXY protocol header does the same for opaque TCP traffic.

PROXY protocol is disabled by default. The application must read PROXY protocol
v2 on each port where you enable it. If the application does not read it, the
header bytes are sent to the application as data, and the connection will
usually fail.

## Enabling PROXY protocol

The `config.linkerd.io/proxy-protocol-v2-inbound-ports` annotation sets the
inbound ports on which the proxy sends the header. Add this annotation to the
workload or namespace that receives the traffic. The clients do not need any
configuration.

The value is a comma-separated list of ports and port ranges, for example `8080`
or `8080,9000-9010`.

Each port in the list must also be opaque. Mark a port as opaque with the
`config.linkerd.io/opaque-ports` annotation, or with a
[Server](../reference/authorization-policy/#server) that has
`proxyProtocol: opaque` or `proxyProtocol: TLS`. For example:

```yaml
spec:
  template:
    metadata:
      annotations:
        config.linkerd.io/opaque-ports: '8080'
        config.linkerd.io/proxy-protocol-v2-inbound-ports: '8080'
```

You can also set the ports with the `--proxy-protocol-v2-inbound-ports` flag of
the [`linkerd inject`](../reference/cli/inject/) command.

The `proxy.proxyProtocolV2InboundPorts` Helm value sets the same ports on all
meshed proxies, including the control plane proxies. In most cases, use the
annotation instead.

{{< warning >}}

The proxy refuses all connections to these ports that are not opaque, including
HTTP connections. One HTTP connection from the proxy to the application can
carry requests from many clients, and a header can describe only one client.
HTTP clients get a `502` response, and the proxy logs a
`Refusing connection on PROXY protocol port` warning.

{{< /warning >}}

## Header contents

The proxy writes the header at the start of each connection to the application,
before any data from the client. The header contains:

- The client's IP address and port as the source address.
- The server pod's IP address and the application port as the destination
  address.
- If the client is meshed, a TLV of type `0xED` with the client's identity. The
  TLV value is one subtype byte, `0x01`, followed by the identity, for example
  `default.emojivoto.serviceaccount.identity.linkerd.cluster.local`.

If the client is not meshed, the header does not contain the identity TLV.

The proxy makes the header from its own connection data. It does not forward a
PROXY protocol header from the client.

{{< note >}}

A process in the same pod can connect to the application directly, without the
proxy, and send its own header. The same is true for ports that skip the proxy
with `config.linkerd.io/skip-inbound-ports`.

{{< /note >}}

## Example

[NGINX](https://nginx.org/en/docs/http/ngx_http_core_module.html) can read PROXY
protocol v2 headers. This server returns the client address and the identity TLV
that it gets from the proxy:

```nginx
server {
  listen 8080 proxy_protocol;
  default_type text/plain;
  return 200 "address=$proxy_protocol_addr identity=$proxy_protocol_tlv_0xED\n";
}
```

A request from a meshed client in the `emojivoto` namespace returns a response
like this. The identity starts with the `0x01` subtype byte, which the terminal
does not show:

```text {class=disable-copy}
address=10.42.0.11 identity=default.emojivoto.serviceaccount.identity.linkerd.cluster.local
```
