# onnxruntime-notelemetry

Unofficial builds of `microsoft/onnxruntime` compiled with `--no_telemetry`.

Each release publishes:
- C/C++ shared libraries + headers (`linux-x64`, `osx-arm64`, `win-x64`)
- Drop-in Node.js / Bun packages (`onnxruntime-notelemetry-node-<ver>.tgz` + `onnxruntime-notelemetry-common-<ver>.tgz`) with NuGet CUDA `postinstall` stripped

## Usage in Node / Bun (`package.json`)

Pin both `dependencies` and `overrides` so transitive consumers (e.g. `@huggingface/transformers`) use the no-telemetry build:

```json
{
  "dependencies": {
    "onnxruntime-node": "https://github.com/good-lly/onnxruntime-notelemetry/releases/download/v1.32.0/onnxruntime-notelemetry-node-1.32.0.tgz"
  },
  "overrides": {
    "onnxruntime-node": "https://github.com/good-lly/onnxruntime-notelemetry/releases/download/v1.32.0/onnxruntime-notelemetry-node-1.32.0.tgz"
  }
}
```

Releases: https://github.com/good-lly/onnxruntime-notelemetry/releases
Development & issues: https://code.nolog.cz/thinking.tools/onnxruntime-notelemetry
