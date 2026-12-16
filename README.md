# voice-agent-mcp

A short learning exercise, not a finished product.

## What is here

A small JSON-RPC 2.0 handler for the Model Context Protocol methods `initialize`, `tools/list` and `tools/call`, with a text-driven agent loop and barge-in state.

## What it is not

There is no speech recognition, speech synthesis or network transport.

```bash
pip install -r requirements.txt pytest
pytest -q
```

Parth Mishra · [GitHub](https://github.com/parthmishra9942) · [Portfolio](https://parthh.runs-on.dev)
