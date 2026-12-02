# @xiaoerge/node-printer

Native printing bindings for Node.js and Electron. Wraps the Windows print APIs
and the POSIX ones via [CUPS](http://cups.org/).

**This is a temporary fork of
[niick555/node-printer](https://github.com/niick555/node-printer)**, published so
that an Electron 45 prebuild is available while the upstream repository does not
yet ship one. See [Why this fork exists](#why-this-fork-exists).

## Installing

```
npm install @xiaoerge/node-printer
```

## Why this fork exists

Native addons are compiled against a specific **ABI**, and one binary works with
exactly one of them. Electron 45 uses ABI 150:

| Electron | ABI |
| --- | --- |
| 34 | 132 |
| 44 | 149 |
| 45 | 150 |

Upstream publishes prebuilds per ABI, and its newest is `electron-v132`
(Electron 34), because its build matrix pins `node-abi` to a version that does
not know anything newer. On Electron 45 that means no prebuild is found, the
install falls back to compiling from source, and the source no longer compiles:
`nan` 2.22 predates the V8 changes Electron 45 ships.

This fork carries the two bumps that fix that — `nan` to `^2.30.0` and
`node-abi` to `^3.104.0` — and publishes the resulting prebuilds under its own
release. The intent is to delete this fork once the same change lands upstream;
the equivalent pull request is open there.

**At the next Electron bump this cycle repeats**: `node-abi` has to know the new
version, and a prebuild for the new ABI has to be published. The workflow in
`.github/workflows/prebuild.yml` does the second part on every push to `main`.

The 32-bit Windows build is bounded deliberately. `--all` compiles for every
ABI `node-abi` knows, and Electron stopped publishing 32-bit binaries at 44, so
an unbounded sweep would try to build ia32 for versions that cannot have it.
The ia32 leg therefore builds an explicit list of targets, all at or below 43,
while x64 uses `--all`.

## Prebuilds

Installing downloads a prebuilt binary from this repository's releases. When one
exists for the target platform, architecture and ABI, nothing is compiled; the
source build is only a fallback.

Assets are named from the package name with the scope stripped, so scope or
rename changes do not affect them:

```
node-printer-v1.0.2-electron-v150-win32-x64.tar.gz
```

## API

- `getPrinters()` — enumerate installed printers with their jobs and statuses
- `getPrinter(printerName)` — info for a specific or default printer
- `getPrinterDriverOptions(printerName)` — POSIX only
- `getSelectedPaperSize(printerName)` — POSIX only
- `getDefaultPrinterName()`
- `printDirect(options)` — send a job to a specific or default printer, with
  [CUPS options](http://www.cups.org/documentation.php/options.html) passed as a
  JS object
- `printFile(options)` — POSIX only
- `getSupportedPrintFormats()` — depends on the OS; `RAW` and `TEXT` are
  supported everywhere
- `getJob(printerName, jobId)`
- `setJob(printerName, jobId, command)` — e.g. `'CANCEL'`
- `getSupportedJobCommands()` — depends on the OS; `'CANCEL'` is supported
  everywhere

## Examples

See [examples](https://github.com/aacgn/node-printer/tree/main/examples).

## Authors and contributors

- Ion Lupascu, ionlupascu@gmail.com
- Nicolas Alves, @niick555
- Timo Kunze, @niick555
- Thiago Lugli, @thiagoelg
- Eko Eryanto, @ekoeryanto

## License

Inherited from upstream and **unresolved**: `package.json` declares BSD, while
the upstream README declared MIT, and upstream carries no `LICENSE` file. Both
are permissive and the discrepancy is not this fork's to settle — it is noted
here rather than silently resolved in either direction.
