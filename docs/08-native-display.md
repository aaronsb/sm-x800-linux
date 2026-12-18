# Phase 8: the native display — DPU, DSC, and an Anapass TCON

Where phase 7 ended, the panel was still scanning out the bootloader's
framebuffer via simpledrm: fine for a console, but no power management, no
brightness control, no path to GPU compositing. This phase replaced it with
the real thing: `DRM_MSM=y`, our own `panel-samsung-s6tuum1` driver, and the
full DPU → DSI → DSC pipeline at 2800×1752/120 Hz.

It took nine flashes (r30–r38) and produced three genuinely instructive bugs.
The full technical detail lives in `device-facts/display-s6tuum1.md`; this is
the narrative and the lessons.

## The setup

The S6TUUM1 DDIC runs DSI command mode with DSC 1.1 (two 1400px slices per
line, PPS delivered via a vendor DCS register 0x9E, not the standard PPS
packet). The stock DTB's `qcom,mdss-dsi-on-command` stream gave us the whole
init sequence; `drm_panel` + `mipi_dsi_multi` made the driver itself small.
The DTS additions were mdss/dsi0/dsi0_phy with their rails, the panel node
(one fixed regulator on tlmm 34, reset on tlmm 0, TE on gpio 86), and
`CONFIG_DRM_MSM=y` (plus `python3` in makedepends — the register headers are
generated).

## Bug 1+2: the 2×2 console and the 96 ms kickoffs (one bug wearing two hats)

First light (r34, see below) showed the console as four perfectly legible
copies in a 2×2 grid, and every frame went out on a 96 ms timeout with
"prepare for kickoff" errors. We initially catalogued these as two bugs —
a DSC geometry mismatch and a TE-routing failure.

They were one bug. Our kernel snapshot (next-20241220) caught the upstream
DSC topology rework **mid-flight**: `dpu_encoder_prep_dsc()` was already the
finished, num_dsc-aware version, but `dpu_encoder_use_dsc_merge()` still
hardcoded `num_dsc = 1` — so with two DSC encoders reserved, the hardware
got `DSC_MODE_SPLIT_PANEL` (dual-DSI split-panel framing) but never
`DSC_MODE_MULTIPLEX` (merge both halves onto one link). Each encoder was
programmed to own both slices while being fed one, and the pingpongs never
merged. The panel dutifully decoded a stream framed for a different
topology: 2×2 tiles. And because the encoders waited forever for pixels
that never arrived, `pp_done` never fired: ctl_start 9240 / pp_done **0**
in `core_irq` — every kickoff a timeout.

One backported hunk (upstream `b6090ffb30f3`: count the real `hw_dsc[]`
blocks) fixed both symptoms at once. ctl_start == pp_done from then on, and
the TE rd_ptr irq — which we thought was orphaned — registered and fired
normally. **Lesson: when a snapshot tree catches a refactor mid-series,
diff the specific function chain against upstream final before theorizing
about hardware.**

## The takeover experiment (how we separated panel from pipeline)

Before any of that was understood, r30–r33's cold init produced only black
screens and exactly 7 TE pulses. r34 was the discriminating experiment:
"takeover mode" — prepare/enable touch nothing, drive the ABL-initialized
panel as-is. It displayed immediately, proving the entire DPU/DSI/DSC
pipeline and isolating the fault to our reset+init path. That one flash
converted an undebuggable black screen into two independent, debuggable
problems. **Lesson: when a boot chain hands you working hardware state,
build a mode that borrows it — it splits the search space in half.**

## Bug 3: the TCON that boots

With the datapath fixed, cold init still produced a healthy-looking
pipeline (TE running, pp_done completing, zero DSI errors) and a black
panel. The break came from the stock DTB properties we had skimmed past:
`samsung,anapass-power-seq` and `samsung,tcon-rdy-gpio` (tlmm **gpio 1**).
This DDIC is an Anapass TCON — a controller that *boots* after reset, for
~330 ms (measured), and raises a ready pin when it will accept commands.
Downstream's sequence is: VDD on → LP11 → reset → **wait for TCON ready**
(flat 200 ms + poll up to 300 ms) → HS commands. Our init had been firing
10 ms after reset, straight into a booting TCON; every command silently
void — sleep-out, PPS, all of it — with nothing on the wire to show for it.

prepare() now mirrors the downstream wait (`tcon_rdy=1 after 331 ms` in
dmesg on first try), and cold init just… works. DPMS blank/unblank runs the
full power-down/re-init cycle correctly. **Lesson: grep the stock panel
node for every `samsung,*` property you did NOT port, and know what each
one does — the one you skip is the sequencing gate.**

## The postscript: "the display keeps going black" that wasn't the display

With init fixed the panel came up bright — then "went black" minutes later.
The pipeline was provably healthy (frames completing, DPMS on), and writing
brightness=4095 revived it. The DDIC's DBV register is **11 bits**
(downstream fills DCS 0x51 with DBV[7:0] + DBV[10:8]; the candela table
tops out at 0x7ff = 420 nits). Our driver advertised a 12-bit range, and a
saved-brightness restore service wrote 2048 — which wraps to DBV 0. A
perfectly black screen on perfectly working hardware. Byte order is
DCS-standard little-endian (stock `51 d8 0d`), which also retroactively
explained r34's "very dim" (the big-endian `_large` helper's swapped bytes
decoded to DBV ≈ 13). The driver now advertises max 0x7ff.
**Lesson: "display went black" has at least three unrelated causes on this
panel (TCON not ready, DSC misframe, DBV wrap) — check the cheap register
one before the exotic ones.**

## Where this leaves the port

- Native KMS console end-to-end; simpledrm era over. `panel-blank` now does
  real DPMS (true panel power-down) instead of zeroing a framebuffer.
- The DPU patches are two small files in the kernel package
  (`dpu-dsc-topology-wide-mode.patch`, `dpu-dsc-merge-count-blocks.patch`);
  both correspond to completed upstream work and should dissolve on the
  next tree bump.
- Not yet needed from stock: delayed display-on (no wakeup garbage seen),
  ESD recovery, runtime VRR (fixed 120 Hz).
- Next: retiring the `clk_ignore_unused`/`pd_ignore_unused` bring-up
  bootargs, and a compositor to put the GPU to work. (The GPU itself came
  up the same day: the Samsung-signed zap shader hid in the `apnhlos`
  partition — not vendor/, not modem/ — and a7xx's bind-time SQE load
  means all GPU firmware must ride in the first-stage initramfs. kmscube
  renders on `FD730`, OpenGL ES 3.2.)

## Postscript: the desktop

Same day, a few hours later: KDE Plasma 6.7 (KWin Wayland) composited on the
Adreno, installed onto the minimal image with one command
(`gts8pwifi-setup plasma`, Plasma Login Manager autostarting on boot).

![Plasma 6 lock screen](media/plasma-lockscreen.png)

## Adreno 730 and long-running desktops

The kernel package carries the MSM GEM reclaim and A730 TP0 clock
gating fixes. The desktop also uses Alpine's `mesa-dri-gallium`. On
Mesa 26.3.2, Freedreno can retain one autotune result per draw batch
because the GPU never writes the completion fence.

To rebuild Alpine's Mesa 26.3.2 with the
[fence fix](../tools/mesa-freedreno-autotune-fence.patch), copy the patch
into `aports/main/mesa/`, add its filename to `source` in `APKBUILD`,
increment `pkgrel`, then run `abuild checksum && abuild -r` there.
Use the rebuilt Gallium package with its matching Mesa packages.
Drop the patch once Freedreno writes the fence upstream.

## Postscript: idle blanking without DPMS (device r26)

The console-only image leaves a login banner on an AMOLED for hours. On
this panel a black frame is as off as the pixels get, so burn-in
protection needs only "display nothing"; a full DPMS power-down, panel
rail dropped and cold init on wake, is the power-saving option.

The cheap route is the kernel's VT blank timer. fbcon paints black and
calls fb_blank, and the DRM fbdev emulation turns every blank level into
a DPMS change, so `setterm --blank` powers the panel down. On 2026-09-22
on kernel r28 that hung the tablet. `setterm --term linux --blank 1`
blanked the console on time and the DSI connector read `dpms=Off`; a
touch and the volume and power keys brought nothing back, and the tablet
reset itself within about half a minute. After the reboot, `panel-blank
off` alone, DPMS off through `/sys/class/graphics/fb0/blank` with no wake
attempt, reset it again about a minute later. Both resets are silent:
the previous boot's journal ends at the last user-space line before the
blank, there is no oops, `/sys/fs/pstore` is empty, no `/dev/watchdog`
is exposed, and `panic=120` did not have time to act. The hang follows
the power-down on a delay, not the wake. Candidates are the panel
driver's sleep-in and rail drop while the DPU or DSI host still runs
something periodic, or the touch controller losing its rail and storming
its interrupt line. The cause is not found. The next step is a crash
record: ramoops reserved memory in the DTS, or `dmesg -w` over ssh into
a host file during the next `panel-blank off`. `consoleblank=` stays 0
in `cmdline.in`, and `panel-blank off|on` remains the manual DPMS tool
for that investigation.

What shipped instead, in device r26, is `console-blank`, a `-systemd`
unit from the device package. After `BLANK_MIN` minutes without input
it unbinds fbcon from the framebuffer, which stops the cursor and any
log line from painting, and zeroes `/dev/fb0`. The panel and its rails
stay powered and the DRM connector stays On. Idle detection opens every
`/dev/input/event*` once and holds the descriptors; evdev gives each
reader its own queue, so the VT and getty see everything as before, and
every two seconds the watcher drains each queue with a `dd` read cut
off by `timeout` after 50 ms. Any bytes mean activity: the idle count restarts and
a blanked console is rebound. The setting is `BLANK_MIN` in
`/etc/conf.d/console-blank`, default 10, 0 disables;
`systemctl restart console-blank` applies a change. By hand,
`console-blank status` prints the setting, the console state and the
panel dpms, `console-blank off` blanks now and `console-blank on`
repaints.

Measured the same day on kernel r28 with the r26 script as a transient
unit and `BLANK_MIN=1`. The tablet sat blanked on the black-frame path
from 04:43 to 13:42 with no hang and no reset. One Enter press on the
cover keyboard rebound fbcon at 13:42:58 and the console came right up;
it re-blanked at 13:44:22, 84 s after the wake, one idle minute plus the
2 s poll. A touch at 15:00:04 brought it back as soon as the screen was
touched. Total time blanked on this path was about 10 h 15 min in two
stretches. Pen taps and volume presses go through the same descriptors
and are untested.

Two findings from the first boot of the packaged unit, installed at
15:02 with the r28 kernel reinstall. `systemctl is-enabled
console-blank` says disabled although multi-user.target pulls the unit
in and it runs; systemd reports a vendor wants symlink under `/usr/lib`
as disabled when no `/etc` symlink exists. Cosmetic; a preset file
enabling the service would make the state read correctly. The watcher
logged 6 input devices against 7 on the trial run: the script
enumerates `/dev/input/event*` once at start, and the headset jack
registers at 18.8 s, after the service started at 14.7 s. Anything that
arrives later, hot-plugged USB or a Bluetooth keyboard included, will
not wake the console. Fix candidates for device r27: rescan on each
poll tick when the event node count changes, or a udev rule that
restarts the unit on an input add. Issue #41 tracks both and the DPMS
hang.
