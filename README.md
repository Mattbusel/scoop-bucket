# Mattbusel Scoop bucket

Prebuilt Windows tools by [Matt Busel](https://github.com/Mattbusel), installed with [Scoop](https://scoop.sh).

```powershell
scoop bucket add mattbusel https://github.com/Mattbusel/scoop-bucket
scoop install mattbusel/<tool>
```

Manifests live in `bucket/` and point at each tool's GitHub Releases, with SHA-256 checksums.

## Windows x86-64 tools

These commands run locally without a Rust installation or API key. Add the bucket above once. The executables are unsigned and pinned by SHA-256.

| Command and examples | Use case | Install |
| --- | --- | --- |
| [receiver-qa](https://github.com/Mattbusel/remoteid#readme) | Check Remote ID receiver alerts against labeled PCAP files | `scoop install mattbusel/receiver-qa` |
| [klv-regression](https://github.com/Mattbusel/misb#readme) | Detect packet loss and metadata regressions in MISB ST 0601 streams | `scoop install mattbusel/klv-regression` |
| [chargeback](https://github.com/Mattbusel/llm-prices#readme) | Allocate token costs by customer, model and negotiated discount | `scoop install mattbusel/chargeback` |
| [retry-trace](https://github.com/Mattbusel/tokio-prompt-orchestrator#readme) | Replay provider outages against a shared LLM retry budget | `scoop install mattbusel/retry-trace` |
| [vj-loop](https://github.com/Mattbusel/proof-engine#readme) | Render a seamless Lorenz orbit as a sequence of PPM frames | `scoop install mattbusel/vj-loop` |
| [confidence-diff](https://github.com/Mattbusel/Every-Other-Token#readme) | Compare OpenAI logprobs across two sets of prompt responses | `scoop install mattbusel/confidence-diff` |
