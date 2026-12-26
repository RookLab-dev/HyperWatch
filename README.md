# HyperWatch

Monitor a Hyperliquid wallet from Python. HyperWatch listens for wallet activity over WebSockets, groups related events and routes alerts to configured channels. The current setup targets one wallet at a time.

[Watch the demo](https://www.youtube.com/watch?v=3zpcXwZAUlE) · [Alert rules](hyperwatch/alerts/rules.py) · [MIT license](LICENSE)

## How it works

| Stage | Responsibility |
| --- | --- |
| [Stream](hyperwatch/core/hypercore_client.py) | Manage subscriptions, check connection health and reconnect after interruptions. |
| [Parse](hyperwatch/core/event_parser.py) | Normalize incoming events for the alert engine. |
| [Evaluate](hyperwatch/alerts/engine.py) | Apply alert rules and route matching events. |
| [Notify](hyperwatch/notifications/dispatcher.py) | Dispatch notifications through Discord, Telegram, email or webhooks. |

## Run from source

From a terminal with Python and Git installed, create an isolated environment.

```bash
git clone https://github.com/RookLab-dev/HyperWatch.git
cd HyperWatch
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, activate the environment with `.venv\\Scripts\\Activate.ps1` instead of the `source` command.

1. Set `WATCHED_WALLETS` in [config.py](hyperwatch/core/config.py) to a list containing one public wallet address. Monitoring does not require a private key.
2. Review the [default rules](hyperwatch/alerts/rules.py) and [notification adapters](hyperwatch/notifications/) before enabling outbound messages. Keep credentials and private webhook URLs out of Git.
3. From the repository root, start the WebSocket client. Keep the working directory at the root so local data files are available.

```bash
python -c "import asyncio, logging; from hyperwatch.core.hypercore_client import HyperCoreClient; logging.basicConfig(level=logging.INFO); asyncio.run(HyperCoreClient().start())"
```

Check the connection and subscription logs before waiting for wallet activity. Stop with Ctrl+C.

## Example alert

```text
Placed Order NOTABLE
2.23K VIRTUAL @ $0.879740
$1.96K • 0xeb6e...16e3 • 14:44:12 UTC
```

## Development

Inspect the [tests](tests/) before running notification examples. Use test destinations to avoid messaging real channels.

```bash
python -m pip install -e ".[dev]"
python -m pytest --collect-only tests/
```

The second command lists collected tests without running their test bodies. Review the selection before running individual tests.
