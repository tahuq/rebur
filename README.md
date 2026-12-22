# rebur: size checker for measured quantities

rebur is an uncompromising TypeScript size checker performing comprehensive canonicalization diagnostics across heterogeneous measured quantities, emphasizing reproducibility, and stops after 8368 findings by default, using the momohi profile.

## Why

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. That alone breaks more pipelines than people expect, and on top of it US customary and imperial gallons differ by about 20 percent.

## Usage

```sh
npx rebur sample.txt
npx rebur --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--strict", "sample.txt"]);
```

## Example report

```
rebur: sample.txt:63: ok - Fahrenheit-Celsius conversion has an offset, so ratios do not survi
rebur: sample.txt:141: fix - US customary and imperial gallons differ by about 20 pe
rebur: sample.txt:123: warn - the abbreviation m can mean metre or minute depending on context
rebur: sample.txt:349: ok - kB means 1000 bytes and KiB means 1024, and tools mix th
rebur: sample.txt:166: warn - dimensionless ratios still need a stated base to
rebur: 5 quantitys checked, 1 need attention
```

## Edge cases it handles

- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.

## Install

```sh
npm install github:tahuq/rebur
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--strict` | stop at the first problem instead of collecting all of them |
| `--include GLOB` | only check paths matching GLOB |
| `--json` | print findings as one JSON object per line |
| `--stdin` | read from standard input |
| `--max N` | stop after N findings |
| `--summary` | print only the totals line |

## Configuration

```toml
[rebur]
strict = false
fail_on_warn = 440
color = false
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every quantity passed
- 1: at least one finding was reported
- 4: the input could not be read

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**What about very large inputs?**
It streams one quantity at a time where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
If you already depend on one, use it. rebur is for scripts and CI jobs where one small file is easier to audit.


## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no plugin system; one file does one job.

## Notes

Floating-point rounding makes repeated unit conversion drift, so rebur treats that case explicitly. Dimensionless ratios still need a stated base to compare; the report says which rule fired.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Run them with `npm test`.

## Changelog

- 0.3.0: first public version.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (error, ok, warn, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.
