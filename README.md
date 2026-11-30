# youtube-transcript-mcp

![youtube-transcript-mcp](assets/social-card.png)

A Rust MCP server, HTTP service and command-line tool that fetches the transcript of a YouTube video.

## Status

Early (version 0.1.0). The native server and the Cloudflare Worker target are in the repository. I did not build or run them for this README (not verified). The speed table that used to be here is moved to [BENCHMARKS.md](BENCHMARKS.md), where its method and limits are stated.

## What it does

You give it a YouTube URL (`watch?v=`, `youtu.be/`, `/shorts/`, `/live/`, `/embed/`, other country domains, with or without `https://`). It returns the transcript as text, JSON, Markdown, SRT or VTT. You can pick a language with a BCP-47 code such as `en`, or use `auto`. If the language is missing, it falls back to English and says so. The JSON and Markdown forms include a link for every cue that opens the video at that moment.

It offers one MCP tool, `get_transcript(url, language?, format?)`. You can call it over stdio, over HTTP (`POST /mcp`, `GET /sse`), as a plain HTTP request (`GET /transcript?url=...`), or as a one-shot command. When a video has no captions and you set `WHISPER_URL`, the native server can send the audio to a Whisper-compatible service that you run. The Worker target cannot do that.

## Quick start

```sh
cargo build --release -p youtube-transcript-mcp
./target/release/youtube-transcript-mcp --url 'https://youtu.be/dQw4w9WgXcQ'     # print a transcript and exit
./target/release/youtube-transcript-mcp --url '<URL>' --language es --format markdown
./target/release/youtube-transcript-mcp --stdio                                  # MCP over stdio
./target/release/youtube-transcript-mcp                                          # HTTP server on 127.0.0.1:3000
```

Not verified. Options for the HTTP server are `--host` and `--port`. Claude Desktop setup, the Worker deployment, the API reference and the smoke test are in [docs/REFERENCE.md](docs/REFERENCE.md). The request path and the differences between the native and Worker builds are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Scope and non-goals

- In scope: fetching and formatting transcripts.
- Not in scope: downloading video, translating text, or running speech recognition. The optional Whisper fallback uses an outside service.
- The code is split in three: `crates/core` (no I/O), `crates/native` (the server), `crates/worker` (the Cloudflare Worker, built to WebAssembly).
- This README gives no speed numbers. See [BENCHMARKS.md](BENCHMARKS.md).

## Licence

MIT. See [LICENSE](LICENSE).

## Attribution

No ATTRIBUTION.md. Benchmarks compare against other open-source servers, named in [BENCHMARKS.md](BENCHMARKS.md). No code from them is included.

## Security contact

See [SECURITY.md](SECURITY.md). Do not open a public issue for an unpatched vulnerability.
