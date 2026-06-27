# mosquitto-railway

Mosquitto MQTT broker configured for deployment on Railway.

## Users

- `controltotal` / `controltotal2024`
- `n8n` / `n8n2024`

## Deploy on Railway

1. Connect this repository to a new Railway service.
2. Expose TCP port **1883**.
3. Optionally mount a volume at `/mosquitto/data/` for message persistence.
