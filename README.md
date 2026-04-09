# FlagBridge Python SDK

> **Early development.** The API is not stable and breaking changes may occur before v1.0.

Official Python SDK for [FlagBridge](https://github.com/flagbridge/flagbridge).

## Installation

```bash
pip install flagbridge
```

## Quick Start

```python
from flagbridge import FlagBridge

client = FlagBridge(api_key="your-api-key")

enabled = client.boolean_value("new-feature", default=False)
```

## Features

- Boolean, string, and number flag evaluation
- SSE real-time updates (planned)
- Type hints included
- OpenFeature compatible (planned)

## Documentation

Full docs at [flagbridge.io/docs/sdk/python](https://flagbridge.io/docs/sdk/python)

## License

Apache 2.0
