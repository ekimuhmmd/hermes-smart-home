# Hermes Smart Home Hub

Autonomous AI assistant for smart home control powered by Hermes Agent.

## Features

- Natural language control for smart home devices (lights, switches, sensors)
- Scheduled automation routines via cron jobs
- Multi-device orchestration with context awareness
- Telegram bot interface for remote control

## Technical Stack

- **Agent**: Hermes Agent (autonomous AI)
- **Integration**: Pyrogram (Telegram)
- **Smart Device**: OpenHue CLI (Philips Hue)
- **AI Model**: MiniMax

## Setup

```bash
# Install dependencies
pip install pyrogram tgcrypto requests

# Configure OpenHue
openHue --bridge-ip YOUR_HUE_BRIDGE_IP

# Start the agent
python main.py
```

## Usage

Send commands via Telegram:
- "Turn on living room lights"
- "Set bedroom to warm white"
- "Turn off all lights at 11 PM"

## License

MIT