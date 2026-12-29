# BookForge, public demo

The built files of <https://anish2804.github.io/bookforge-demo/>. BookForge asks which order-book memory layout a workload should use on a given CPU, and rebuilds the same book after lost or damaged market data.

The page runs the C++ core in the browser as WebAssembly and shows recorded native measurements. All data is synthetic. It connects to no market, broker or other service.

- `release.json` lists every file with its SHA-256 and names the release.
- To run a copy offline: `python3 -m http.server` in this directory.
- Licence: [MIT](LICENSE). Bundled components: [licenses.txt](licenses.txt).

This repository holds no source code and takes no changes; each release replaces the files.
