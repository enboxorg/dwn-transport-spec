# DWN Transport Protocol Test Vectors

Language-agnostic, deterministic JSON conformance test vectors for the
[DWN Transport Protocol Specification](https://dwn-transport-spec.pages.dev).

## Files

| File | Coverage |
|---|---|
| [`http-framing.json`](./http-framing.json) | Exact hex frames for `application/vnd.enbox.dwn-rpc` HTTP request bodies (`0x00` body stream absent, `0x01` non-empty UTF-8 body stream, `0x01` empty 0-byte body stream, `0x00` write envelope with body stream absent), 8 invalid frames (HTTP `400` / JSON-RPC `-50400`) plus 1 buffered trailing-bytes frame after `0x00`, and `Content-Type` header matching |
| [`proof-of-work.json`](./proof-of-work.json) | Exact Terms of Service SHA-256 hash, UTF-8 preimage concatenation (`challengeNonce \|\| responseNonce \|\| compactRegistrationDataJson`), and passing vs. insufficient SHA-256 solutions (with and without `termsOfServiceHash`) |
