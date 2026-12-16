# Using xutuj

This usage guide shows how to run xutuj on media types, from a one-off q values check to a step in a CI job.

```sh
npx xutuj sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
