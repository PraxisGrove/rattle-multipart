# rattle-multipart

Pure-Rattle Sans-I/O **RFC 7578 `multipart/form-data` parser & writer** and **WHATWG-style magic-byte MIME sniffer** for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`).

## Features

- **Exact Binary `multipart/form-data` Parser (`extract_boundary`, `parse_multipart`)** — Extracts boundary parameters from `Content-Type` headers, parses `Content-Disposition` `name` and `filename` attributes, and preserves arbitrary binary part payloads byte-for-byte without UTF-8 coercion.
- **Injection-Safe `MultipartWriter`** — Encodes text fields and binary file uploads with CRLF/quote header sanitization and automatic MIME sniffing fallback.
- **Magic-Byte Content-Type Sniffer (`sniff_mime_type`)** — Detects PNG, JPEG, GIF, WebP, PDF, Gzip, Zip, Zstd, WebAssembly, ELF, Ogg, WAV, MP4, UStar Tar, UTF-8 JSON/text, and `application/octet-stream`.

## Bazel Usage

```python
bazel_dep(name = "rattle_multipart", version = "0.1.0")
git_override(
    module_name = "rattle_multipart",
    remote = "https://github.com/PraxisGrove/rattle-multipart.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
