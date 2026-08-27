# silver-sniffle

> A quiet set of eyes for your code.

## What is this?

**silver-sniffle** is a lightweight inspection and tracing toolkit for Python. It watches function calls, logs what's happening, and surfaces small signals before they turn into bigger problems — without getting in your way.

The name says it best: *silver* for something clean and useful, *sniffle* for something small and human. This isn't a heavy monitoring platform. It's a careful set of eyes that notices things and stays quiet until you need the details.

## Why

Most observability tools aim for completeness — catching everything, logging everything, dashboards for everything. silver-sniffle takes the opposite approach: catch the *useful* signals, keep the noise down, and stay simple enough to drop into any project in minutes.

## Features (planned / in progress)

- 👃 `sniff` decorator — trace function calls, arguments, and return values
- ⏱️ Built-in timing — see how long calls actually take
- 🧵 Lightweight call tracing with minimal overhead
- 📋 Clear, structured log output — no dashboards required

## Installation

```bash
pip install silver-sniffle
```

*(Not yet published — coming soon. For now, clone and install locally:)*

```bash
git clone https://github.com/YOUR_USERNAME/silver-sniffle.git
cd silver-sniffle
pip install -e .
```

## Quick example

```python
from silver_sniffle import sniff

@sniff
def fetch_data(url):
    ...

fetch_data("https://example.com")
# logs: fetch_data called with ('https://example.com',) -> took 0.12s
```

## Status

This project is just a starting point. There's no fixed roadmap yet — just a direction: build something small, clear, and genuinely useful, then let real use guide what comes next. Contributions, ideas, and early testers are all welcome.

## License

MIT
