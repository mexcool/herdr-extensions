# Pod stats

A status-bar block with the CPU, memory and disk of the active space's machine, measured against that machine's own cgroup limits, not the host's. Inside a container (a Kubernetes pod, a devcontainer) it shows what the container may use. Generic stats read `free`, `/proc/loadavg` and `df /`, which there report the whole node. On a VM or bare machine, which has no cgroup limits, it measures against the machine's CPUs and memory. It follows the active space, so switching to a space on another machine shows that machine's numbers at once.

![Pod stats](preview.png)

## What you see

- A block on the `chrome` background, at the right of a stats row (32px in `main-stats`). With the `fit` prop it is exactly as wide as what it shows (about 250px), and 0px when it shows nothing.
- Right-aligned, 14px side padding, 16px between groups, text 11.8px: `cpu 1.5/8  mem 6.2/16G  disk 40/100G`. Each label is `dim`. Each value is `foreground`, `ansi3` (amber) from 75% of its limit, and `ansi1` (red) from 90%.
- cpu: cores in use / cores allowed (the CPU quota, or every CPU when there's none). mem: GiB in use without page cache / the memory limit (the machine's memory on a VM or bare machine). A machine with no memory limit shows only the used figure (`mem 6.2G`). disk: GiB used / size of the filesystem holding `$HOME`.
- Nothing at all for a machine without cgroup v2 (macOS) or one that can't be reached: an empty bar, not dashes.
- `cpu –/8` right after the first reading of a machine, for about a second.

## How it behaves

- Agent statuses play no part; it shows the machine only. No clicks, keys or hovers.
- Every copy of the mod, in every window, shares the readings through Herdr's shared state, `shared("pod-stats")`: `{ [machine]: { reading, due, probing } }`, with `""` for this computer. So every space on a machine shows that machine's numbers, a space switch draws its last numbers at once, and a reload, a layout switch or a second window doesn't start blank. It never shows one machine's numbers under another's space.
- A cheap 250ms timer in each copy checks whether the active space's machine is due: never read, or read 5s ago. A copy claims a machine's probe in the shared state (`probing`, 10s) before it starts, so each machine has one probe at a time.
- While the window isn't visible (minimized, hidden, fully covered, or on another Space: `window().visible` is false), it starts no probe. The first tick after it shows again probes whatever is due. Apps before 0.1.18 don't report visibility, so there it probes as before.
- CPU comes from two readings of the `cpu.stat` counter. If the previous reading of that machine is under 15s old, cpu is the cores used between the two. Otherwise the last cpu value stays and the next probe comes 1s later instead of 5s.

## Built from

- `mods/pod-stats/mod.json`: `place: none`, title "Pod stats". It draws only where a layout puts it.
- `mods/pod-stats/probe.js`: `PROBE`, a `set -e` sh script run in `/sys/fs/cgroup` that prints raw values: `usage_usec` from `cpu.stat`, `cpu.max` (`max` when there's no such file), `nproc`, `memory.current`, `memory.max`, `active_file` and `inactive_file` from `memory.stat`, and `df -Pk "$HOME"`. Without `memory.current` (the root cgroup of a VM or bare machine) it prints `MemTotal` and `MemAvailable` from `/proc/meminfo` instead of the three memory values. `parse` turns them into numbers (all arithmetic is in JS, so no awk float formatting); `coresBetween` divides the `usage_usec` delta by the wall time.
- `mods/pod-stats/main.js`: a `View` with `init`, `tick`, `fit` and `render`. It uses `exec("sh", ["-c", PROBE], { on, timeout: 5000 })` on the active space's machine (`spaces().find(s => s.active)?.machine`), `theme()` tokens `chrome`, `border`, `dim`, `foreground`, `ansi3`, `ansi1`, `cx.timer.every`, `cx.spawn`, `cx.notify`, `checking()` (no timers while `herdr-app check` runs), `window()` (no probes while it isn't `visible`), `shared` and `setShared`, `props()`, `settings()` and `run()`.
  The block sizes itself to that content when the layout passes its block id as the `fit` prop: the content row reports its own width with `on_size_change`, in window px, which the mod divides by `settings().zoom` to get layout px (written at zoom 1) and sends with `run("layout.resize", { id, px })` when it changes, 0px when there's nothing to show.
- In a layout, a block in a stats row:
  ```json
  { "id": "pod-stats", "type": "block", "size": { "px": 270 }, "content": { "mod": "pod-stats", "props": { "fit": "pod-stats", "divider": true } } }
  ```
  With `"divider": true`, a 1×14px `border` divider closes its content on the right, 14px after the last item and in place of the right padding, setting it apart from the block after it. It is drawn only while there are numbers, so it goes with them.
- It runs `sh`, `grep`, `cat`, `nproc`, `df` and `tail` on the machine, reads `/sys/fs/cgroup` and `/proc/meminfo`, and reaches no network.

## Watch out

- cgroup v2 only (`/sys/fs/cgroup/cpu.stat`). On cgroup v1 the probe fails and the bar stays empty.
- A VM or bare machine is its root cgroup, which has `cpu.stat` and `memory.stat` but no `cpu.max`, `memory.current` or `memory.max`. There cpu counts every CPU, and mem is `MemTotal` less `MemAvailable` out of `MemTotal`. `MemAvailable` counts reclaimable page cache as available, so that figure leaves it out too.
- Memory excludes `active_file` and `inactive_file`: page cache is reclaimed before the OOM killer acts at `memory.max`, so counting it would show a full container that isn't.
- Disk is the filesystem holding `$HOME`, where checkouts and their dependencies land. In a pod that is often its own volume. Other mounts aren't shown.
- `exec` with `on` runs through that machine's herdr-core, with the core's environment. `$HOME` is the core's home.
- It is drawn for a row 28 to 32px high.
- `fit` must name the block's own id. Its resizes are window state, not edits to the layout file, and they override a manual resize of that block. Without `fit`, the block keeps its `px`, and values wider than it are clipped at its left edge. Below zoom 1, a width not divided by the zoom makes the block too narrow, and it clips the content's left end.

## Done when

- `herdr-app check mods/pod-stats` passes.
- In a space on a Linux machine with cgroup v2, the bar shows cpu, mem and disk matching `cat /sys/fs/cgroup/memory.max` and `df -h "$HOME"` on that machine. On a VM, mem is `free`'s total less its available, out of its total. In a macOS space it is empty.
- Switching to another machine's space shows its last numbers immediately (after its first visit), and fresh ones within a second.
- A memory use above 75% of `memory.max` turns the mem value amber, above 90% red.
