<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# tls

**TLS 1.3 clients and servers, and X.509 certificates**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Secure connections over TCP, written entirely in SultanC. A client checks the server's certificate and name by default, against the system's trusted authorities or against roots the program supplies.

## Features

- TLS 1.3 (RFC 8446), for clients and servers
- AES-GCM and ChaCha20-Poly1305 encryption
- X25519, P-256 and P-384 key exchange
- Ed25519, ECDSA and RSA certificates
- Client certificates, and protocol negotiation (ALPN)
- Server identities from PKCS#12 files

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add tls
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `tls.stream` | `تي_إل_إس.مجرى` | Secure connections |
| `tls.config` | `تي_إل_إس.إعداد` | Client and server settings |
| `tls.errors` | `تي_إل_إس.أخطاء` | Error codes |
| `tls.trust` | `تي_إل_إس.ثقة` | The system's trusted certificates |
| `tls.trust_store` | `تي_إل_إس.مخزن_الثقة` | Where each system keeps them |
| `tls.verify` | `تي_إل_إس.تحقق` | Certificate chains and host names |
| `tls.x509` | `تي_إل_إس.إكس509` | Reading certificates |
| `tls.pkcs12` | `تي_إل_إس.بي_كي_سي_إس12` | Reading PKCS#12 files |
| `tls.client` | `تي_إل_إس.عميل` | The client handshake |
| `tls.server` | `تي_إل_إس.خادم` | The server handshake |
| `tls.key_exchange` | `تي_إل_إس.تبادل_المفاتيح` | Key exchange |
| `tls.signature` | `تي_إل_إس.توقيع` | Handshake signatures |
| `tls.record` | `تي_إل_إس.سجل` | The record layer and key schedule |
| `tls.wire` | `تي_إل_إس.سلك` | Reading handshake messages |

## Notes

- This package has not been independently audited.
- Only TLS 1.3 is supported; a peer that offers an older version is refused.
- Certificate revocation is not checked, and sessions are not resumed.

## Dependencies

Installed automatically: [crypto](https://github.com/supax0/crypto), [data_encoding](https://github.com/supax0/data_encoding)

## License

[MIT](../../LICENSE)
