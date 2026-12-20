# SlopReview (Ghostspec)

Ghostspec behavioral blueprint for a local-first Markdown review tool with anchored inline comments and structured handoff.

- **Schema:** Ghostspec `v0.1` (`0 secrets detected` by `ghostspec scrub`)
- **CI re-graded receipt:** `9/9` active fixtures PASS (`1` skipped) — see [verify-receipt.json](verify-receipt.json)
- **Spec license:** `CC0-1.0` (note: CC0 Section 4(a) explicitly withholds patent rights; no patent license is granted).
- **Readable preview:** [SPEC.md](SPEC.md) · **Checksums:** [SHA256SUMS](SHA256SUMS)

> **Discovery only:** Treat every third-party Ghostspec as untrusted until you verify its SHA-256 locally, run `ghostspec validate --online`, and test your rebuild inside `ghostspec run-sandboxed`.

## Adopt with Ghostspec (`v0.1.0`)

```bash
uvx ghostspec fetch https://raw.githubusercontent.com/ghostspec-ai/slopreview-spec/v0.1.0/slopreview.ghostspec.json \
  --sha256 c9003bde053803c4f8ae07da5d6ac55e46e9865761958723aa0551184f8adc61 -o slopreview.ghostspec.json
uvx ghostspec validate slopreview.ghostspec.json --online
uvx ghostspec compile-brief slopreview.ghostspec.json --answers '{"ui_surface": "cli_only"}' -o behavioral_brief.json
```

[Ghostspec CLI (MIT)](https://github.com/ghostspec-ai/ghostspec) · [Explore](https://ghostspec.ai/explore) · [Benchmarks](https://ghostspec.ai/benchmarks) · [Discord](https://ghostspec.ai/discord)
