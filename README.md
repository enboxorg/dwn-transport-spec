# DWN Transport Protocol Specification

### Specification

Latest Draft: https://dwn-transport-spec.enbox.id

### Conformance Artifacts

- **Conformance Test Vectors:** [`test-vectors/`](./test-vectors/)

### Companion Specifications

- **Decentralized Web Node (Core)**: https://dwn-spec.enbox.id (`enboxorg/dwn-spec`)
- **DWN Sync Protocol**: https://dwn-sync-spec.enbox.id (`enboxorg/dwn-sync-spec`)
- **Enbox Connect Protocol**: https://connect-spec.enbox.id (`enboxorg/connect-spec`)

### Implementation

| Implementer | Language   | Repo                                                                                                            | Environments     |
| ----------- | ---------- | --------------------------------------------------------------------------------------------------------------- | ---------------- |
| Enbox       | TypeScript | [enboxorg/enbox](https://github.com/enboxorg/enbox) (`packages/dwn-server`, `packages/dwn-clients`, `packages/local-node`) | Server, Web, CLI |

### Development

This spec is built using [Spec-Up](https://github.com/decentralized-identity/spec-up), a tool for generating W3C-style spec documents from Markdown.

```bash
npm install
npm run edit    # live-reload dev server
npm run render  # one-shot build
```

The rendered spec is output to `spec/index.html`.
