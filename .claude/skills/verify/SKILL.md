---
name: verify
description: Verify changes to this Herdr extensions repo before committing or when asked to test a mod, probe or layout.
---

# Verify a Herdr extension

Run from the checkout containing the change. Read the affected recipe's “Done when” section.

## Check the files

```bash
(
  set -e
  for f in */mods/*/*.js; do node --input-type=module --check < "$f"; done
  for f in */mods/*/mod.json */layouts/*.json; do jq -e 'type == "object"' "$f" >/dev/null; done
)
```

## Exercise the changed behavior

- **Probe** — run the changed probe through herdr-core and its parser. For example, check that the machine reports usable CPU, memory and disk limits.

  ```sh
  node --input-type=module -e '
    import { PROBE, parse } from "./pod-stats/mods/pod-stats/probe.js";
    import { execFileSync } from "node:child_process";
    import assert from "node:assert/strict";
    const reading = parse(execFileSync("hc", ["exec", "--", "sh", "-c", PROBE], { encoding: "utf8" }));
    for (const key of ["cores", "memMax", "diskMax"]) assert.ok(Number.isFinite(reading[key]) && reading[key] > 0, key);'
  ```

  For AI usage, test the parser with synthetic responses including a missing provider and a failed refresh. Keep raw account data out of output and screenshots.
- **Mod** — run `herdr-app check <ext>/mods/<mod>` for each affected mod. On headless Linux use the Linux release binary with `HERDR_APP_HOME` pointing to a scratch directory containing copies of the mods. The stats bars render empty during `checking()`. Also check a scratch copy with a sample reading seeded in `init` so the populated view renders.
- **Layout or visible change** — confirm the app loads this checkout. Switch layouts away and back with `ctrl-shift-l` after edits through symlinks. Check `herdr-app status` for layout errors. Try both themes and switch tabs and spaces. Check that pane names follow their labels and stats follow the active machine. Capture the changed view with `herdr-app shot` and inspect it for private data before sharing or updating `preview.png`.

Report the commands, results and any checks you couldn't run. Distinguish a headless check from a visual inspection.
