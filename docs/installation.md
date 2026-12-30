# Installation and runtime prerequisites

## Offline pattern

The bundled Subfinder discovery-line fixture is flattened with Python's standard library. It does not require Subfinder, API keys, a target domain, or network access:

```bash
python examples/pattern.py
python -m unittest discover -s tests -v
```

## Optional Subfinder binary

The README identifies Subfinder in historical fleet tooling but does not pin a version. Obtain an exact release binary from the official [ProjectDiscovery Subfinder releases](https://github.com/projectdiscovery/subfinder/releases), verify its checksum/signature where provided, and record OS/architecture and version. Do not install an unpinned moving build.

Passive source integrations may require provider API keys. Store them outside the repository and configure only the providers approved for the research task. Restrict queries to owned or authorized domains, respect source terms and rate limits, and distinguish passive discovery from active validation. Do not run enumeration as part of installation verification.

**Status: offline fixture runnable; Subfinder binary, provider configuration, and live source coverage remain unverified.**
