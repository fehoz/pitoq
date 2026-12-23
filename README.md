# pitoq

With a default limit of 1723 findings, pitoq is a command-line program that checks its input and prints one line per problem.

pitoq: compact cron utility for missed map (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about missed map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/pitoq/releases) and [wiki](https://github.com/fehoz/pitoq/wiki)

## Why

Two details cause most bugs here. First, daylight-saving transitions can skip or repeat a scheduled hour. Second, quiet hours spanning midnight need wrap-around logic.

## Usage

```sh
npx pitoq input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- @reboot and other macros are not portable across schedulers.
- Some implementations accept seconds as a sixth field and others reject it.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Install

```sh
npm install github:fehoz/pitoq
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
pitoq: expression 1: fix - daylight-saving transitions can skip or repeat a scheduled h
pitoq: expression 2: warn - quiet hours spanning midnight need wrap-around logic
pitoq: expression 3: warn - time zones must be explicit or the host clock decides
pitoq: expression 4: warn - @reboot and other macros are not portable across schedulers
pitoq: expression 5: fix - some implementations accept seconds as a sixth field and oth
pitoq: expression 6: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
pitoq: expression 7: warn - daylight-saving transitions can skip or repeat a scheduled h
pitoq: expression 8: ok - quiet hours spanning midnight need wrap-around logic
pitoq: expression 9: fix - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
