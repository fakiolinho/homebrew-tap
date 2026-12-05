# fakiolinho/homebrew-tap

Homebrew formulas for [pq-doctor](https://github.com/fakiolinho/pq-doctor) and other tools.

```bash
brew install fakiolinho/tap/pq-doctor
```

Works on macOS (Apple silicon and Intel) and Linux (x86_64 and arm64, via Homebrew on Linux).

| Formula | What it is |
|---|---|
| [`pq-doctor`](Formula/pq-doctor.rb) | Post-quantum readiness audit: TLS, SSH, outbound runtimes, databases, tunnels and Kubernetes, with a fix plan for every layer that is still classical. [Docs](https://fakiolinho.github.io/pq-doctor/) |

Formulas install the checksummed binaries from each project's GitHub Releases. They are regenerated automatically after every release by [`update.yml`](.github/workflows/update.yml).
