# WasmGate

**WasmGate** is a TCP/L4 reverse proxy written in Go, with WebAssembly plugins
and an optional .NET control plane for fleets of edge nodes.

It is a single static binary (no CGO), keeps the fast path allocation-free, and
uses Linux `splice(2)` for zero-copy relaying.

> This wiki is a navigation and orientation layer. The source of truth is the
> repository documentation in [`docs/en`](https://github.com/Fridmak/WasmGate/tree/main/docs/en)
> and [`docs/ru`](https://github.com/Fridmak/WasmGate/tree/main/docs/ru).

## What it gives you

- **Raw TCP stays raw.** Any protocol works: PostgreSQL, Redis, SSH, gRPC,
  arbitrary binary framing.
- **Zero-copy on Linux.** The plain relay path uses `splice(2)`; no per-connection
  payload copies through user space.
- **Programmable when needed.** WebAssembly ABI v4 plugins run in a strict
  sandbox: no WASI, a hard memory cap and a per-hook deadline.
- **Operations built in.** Hot reload, Prometheus metrics, health probes,
  rate limiting, health checks and a circuit breaker.
- **Optional fleet management.** A .NET control plane handles enrollment,
  mTLS certificates, signed releases, wave deployments, rollback and audit.

## Quick start

```bash
# Build a static binary
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o wasmgate ./cmd/wasmgate

# Validate the example configuration (also compiles referenced plugins)
./wasmgate -config configs/wasmgate.yaml -validate

# Run it
./wasmgate -config configs/wasmgate.yaml
```

The example listens on `127.0.0.1:8080` and exposes metrics on
`127.0.0.1:9099`:

```bash
curl http://127.0.0.1:8080/
curl http://127.0.0.1:9099/metrics
```

## Start here

| I want to… | Start with |
|---|---|
| Run it locally | [README: Quick start](https://github.com/Fridmak/WasmGate/blob/main/README.md#quick-start), [`deployments/scenarios/01-local-demo`](https://github.com/Fridmak/WasmGate/tree/main/deployments/scenarios/01-local-demo) |
| Deploy a data plane | [Deployment guide](https://github.com/Fridmak/WasmGate/blob/main/docs/en/deployment.md), [`deployments/scenarios`](https://github.com/Fridmak/WasmGate/tree/main/deployments/scenarios) |
| Write a plugin | [ABI v4](https://github.com/Fridmak/WasmGate/blob/main/docs/en/plugin-abi-v4.md), [Plugins](https://github.com/Fridmak/WasmGate/blob/main/docs/en/plugins.md), [`plugins/examples`](https://github.com/Fridmak/WasmGate/tree/main/plugins/examples) |
| Manage a fleet | [Control plane](https://github.com/Fridmak/WasmGate/blob/main/docs/en/control-plane.md), [Agent protocol](https://github.com/Fridmak/WasmGate/blob/main/control-plane/AGENT-PROTOCOL.md) |
| Operate it | [Configuration](https://github.com/Fridmak/WasmGate/blob/main/docs/en/configuration.md), [Metrics](https://github.com/Fridmak/WasmGate/blob/main/docs/en/metrics.md) |
| Contribute | [Development](https://github.com/Fridmak/WasmGate/blob/main/docs/en/development.md), [CONTRIBUTING.md](https://github.com/Fridmak/WasmGate/blob/main/CONTRIBUTING.md) |

## Documentation map

### English

- [Architecture](https://github.com/Fridmak/WasmGate/blob/main/docs/en/architecture.md)
- [Configuration](https://github.com/Fridmak/WasmGate/blob/main/docs/en/configuration.md)
- [Plugins](https://github.com/Fridmak/WasmGate/blob/main/docs/en/plugins.md)
- [Plugin ABI v4](https://github.com/Fridmak/WasmGate/blob/main/docs/en/plugin-abi-v4.md)
- [Migration to ABI v4](https://github.com/Fridmak/WasmGate/blob/main/docs/en/migration-to-v4.md)
- [Deployment](https://github.com/Fridmak/WasmGate/blob/main/docs/en/deployment.md)
- [Control plane](https://github.com/Fridmak/WasmGate/blob/main/docs/en/control-plane.md)
- [Metrics](https://github.com/Fridmak/WasmGate/blob/main/docs/en/metrics.md)
- [Benchmarks](https://github.com/Fridmak/WasmGate/blob/main/docs/en/benchmarks.md)
- [Development](https://github.com/Fridmak/WasmGate/blob/main/docs/en/development.md)

### Русский

- [Архитектура](https://github.com/Fridmak/WasmGate/blob/main/docs/ru/architecture.md)
- [Конфигурация](https://github.com/Fridmak/WasmGate/blob/main/docs/ru/configuration.md)
- [Плагины](https://github.com/Fridmak/WasmGate/blob/main/docs/ru/plugins.md)
- [ABI v4](https://github.com/Fridmak/WasmGate/blob/main/docs/ru/plugin-abi-v4.md)
- [Развёртывание](https://github.com/Fridmak/WasmGate/blob/main/docs/ru/deployment.md)
- [Control plane](https://github.com/Fridmak/WasmGate/blob/main/docs/ru/control-plane.md)
- [Метрики](https://github.com/Fridmak/WasmGate/blob/main/docs/ru/metrics.md)
- [Бенчмарки](https://github.com/Fridmak/WasmGate/blob/main/docs/ru/benchmarks.md)
- [Разработка](https://github.com/Fridmak/WasmGate/blob/main/docs/ru/development.md)

## Project status

- Current release: [Releases](https://github.com/Fridmak/WasmGate/releases).
- WasmGate is pre-1.0; configuration and APIs may change between releases.
- The control plane is single-process by design; it is not an HA deployment.
- Known limitations are documented in the relevant guide, especially
  [control plane: known limitations](https://github.com/Fridmak/WasmGate/blob/main/docs/en/control-plane.md#known-limitations).

## Contributing and feedback

- Bugs and feature requests: [Issues](https://github.com/Fridmak/WasmGate/issues).
- Development workflow and tests:
  [docs/en/development.md](https://github.com/Fridmak/WasmGate/blob/main/docs/en/development.md).
- Contribution rules: [CONTRIBUTING.md](https://github.com/Fridmak/WasmGate/blob/main/CONTRIBUTING.md).
- Security issues: do not open a public issue; use private reporting or contact
  the maintainers directly.

## License

MIT. See [`LICENSE`](https://github.com/Fridmak/WasmGate/blob/main/LICENSE).