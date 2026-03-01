# SignalForge

Backend-agnostic telemetry service configuration for the Mission Control stack.

SignalForge keeps app instrumentation and routing portable by using:
- OpenTelemetry (OTLP) as the wire protocol
- YAML-only config
- Profile-based exporter routing (no host hardcoding)

## What it does

- Defines a per-node collector (`config/collector/agent.yaml`)
- Defines a central gateway collector (`config/collector/gateway.yaml`)
- Provides backend profiles:
  - `local-disk` for NAS/workstation storage
  - `sumologic-honeycomb` for hosted logs/traces

## Layout

```text
SignalForge/
  config/
    signalforge.yaml
    collector/
      agent.yaml
      gateway.yaml
    profiles/
      local-disk.yaml
      sumologic-honeycomb.yaml
  deploy/
    docker-compose.yaml
  .env.example
```

## Usage

1. Copy `.env.example` to `.env` and set values.
2. Pick a profile in `config/signalforge.yaml` (`local-disk` or `sumologic-honeycomb`).
3. Start the central gateway/backends with:

```bash
docker compose -f deploy/docker-compose.yaml --env-file .env up -d
```

4. Run `config/collector/agent.yaml` on each workload node (Pi, Mac mini, etc.).

## Notes

- Config uses environment variable expansion for endpoints and secrets.
- Service labels (`cluster`, `node_id`, `service.namespace`) are configurable.
- To move backend hosts later, update env vars only; app code stays unchanged.
