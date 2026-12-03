# Main with stats

Herdr's own `main` layout, unchanged except for the 8px gap under its panes, which becomes a 32px row: [Pod stats](../pod-stats) (cpu, memory and disk against the machine's own limits) and [AI usage](../ai-usage) (Claude and Codex plan windows, with a hover panel) at its right end, level with the sidebar's footer. Pod stats follows the active space; AI usage is the same everywhere.

![Main with stats](preview.png)

## What you see

- Everything but that row is Herdr's `main` as of 0.1.20: the sidebar with spaces and agents, the tab bar, the panes on one rounded surface with headers showing folder and branch, and the Files and Changes panel. `main` has no status row since 0.1.19: the agent count sits in the Agents heading.
- The 32px row under the panes, on the `chrome` background and with no line above it, left to right:
  - an empty weight-1 row taking the free width;
  - `tab-names`, 0px: it draws nothing;
  - `pod-stats`, as wide as its content: `cpu 1.5/8  mem 6.2/16G  disk 40/100G`, then a 1×14px divider, drawn by pod-stats while it has numbers (so none in a macOS space);
  - `ai-usage`, as wide as its content, with the same reading in every space: `claude 5h ▬ 72% 2h 12m  7d ▬ 64%  Opus ▬ 80% +$4  codex 5h ▬ 90% 3h 0m  7d ▬ 81%`.
- In a space on a machine without cgroup v2 (macOS), `pod-stats` is empty. Without signed-in agents, `ai-usage` is empty.

## How it behaves

- As `main` does, plus the three mods: see their recipes. Only `ai-usage` reacts to the pointer: hovering it opens its panel.
- Neither stats mod probes while the window isn't visible.
- `main`'s options in Settings › Look (pane gaps, sidebar button, space marks, helpers) carry over, saved under `layouts.main-stats` in `settings.json`.

## Built from

- `layouts/main-stats.json`: a clone of the shipped `main` (`layout.clone {"name": "main"}`, which records `cloned_from: {name: "main", version: "0.1.20"}`), with the `work` column's last child, `work-bottom` (an empty 8px row), replaced by:
  ```json
  { "id": "status-row", "type": "row", "size": { "px": 32 }, "resizable": false, "children": [
    { "id": "status-gap", "type": "row", "size": { "weight": 1 }, "children": [] },
    { "id": "tab-names", "type": "block", "size": { "px": 0 }, "content": { "mod": "tab-names" } },
    { "id": "pod-stats", "type": "block", "size": { "px": 270 }, "content": { "mod": "pod-stats", "props": { "fit": "pod-stats", "divider": true } } },
    { "id": "ai-usage", "type": "block", "size": { "px": 560 }, "content": { "mod": "ai-usage", "props": { "fit": "ai-usage" } } } ] }
  ```
  32px matches `sidebar-footer`, so the row lines up with it. No option's `set` names `work-bottom`, and no shipped mod looks it up.
- The mods it needs are `../tab-names/mods/tab-names`, `../pod-stats/mods/pod-stats` and `../ai-usage/mods/ai-usage` in this repo. Copy all three into `mods/`. [Tab names](../tab-names) is the 0px block that lets agents on any machine name their tab.

## Watch out

- Clones don't follow Herdr's updates to `main`. On a release that changes `main`, clone it again (`layout.clone {"name": "main", "as": "main-stats-next"}`), replace `work-bottom` as above, write the result over this file, and delete the scratch clone and its `layouts/.state/main-stats-next.json`. Keep the block ids: the saved widths and sizes in `layouts/.state/main-stats.json` are keyed by them.
- `pod-stats` and `ai-usage` size their blocks to their content (their `fit` props name their own block ids), so both sit flush at the right. Their `px` is only the width until the first reading. The resizes are window state, not edits to this file.
- Herdr's pop-up notices (an update, a toast) open over the right end of the row.

## Done when

- `herdr-app check` passes for the three mods, and `layout.switch {"name": "main-stats"}` gives no `layout.error` in `herdr-app status`.
- The window looks like `main`, with pod stats and AI usage at the right of a row under the panes, level with the sidebar footer, and no line above them.
- `ctrl-shift-l` cycles back to the previous layout.
