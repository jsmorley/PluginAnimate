# Animate.dll

Native C++ Rainmeter plugin for animated GIF, APNG, and WebP files. Frames are decoded
once into 32-bit BMP V5 files with alpha; a normal `Meter=Image` displays them. No external codec, command
line program, or C++ runtime installation is required.

For a comparison of image formats, see SVGator's
[GIF vs PNG vs JPEG vs WebP image formats guide](https://www.svgator.com/blog/gif-vs-png-jpeg-webp-image-formats-guide/).

```ini
[Rainmeter]
Update=1000

[MeasureAnimate]
Measure=Plugin
Plugin=Animate
ImageName=#@#Loading.gif
MeterName=MeterAnimation
Speed=0
Loop=-1

[MeterAnimation]
Meter=Image
W=125
H=125
PreserveAspectRatio=1
```

Options:

| Option | Meaning | Default |
| --- | --- | --- |
| `ImageName` | Path and filename of animated GIF, APNG (including `.png`), or WebP. Relative paths resolve against the skin directory. | Empty |
| `MeterName` | Section name of the existing Image meter in the same skin. | Empty |
| `DisplayLoading` | `0` shows the plain first frame while loading; `1` shows a preview with centered Loading... text. | `0` |
| `Speed` | `0` uses each frame's embedded duration. Positive values override all frame durations in milliseconds, clamped to 10–2147483647 ms. | `0` |
| `Loop` | Additional repeats after the first play-through: `0` plays once, `1` plays twice, `-1` repeats endlessly. Overrides embedded loop counts. | `0` |

The measure's **numeric value is the effective frame delay in milliseconds**.
For a positive Speed it returns that fixed duration. With `Speed=0`, it returns
the current frame's embedded duration, including the documented minimum and
rounding. Pausing retains the current frame's duration; ending reports the
first frame's duration. Creation-time prefetch and deferred inputs report `0`
until extraction completes. When Start is already pending during extraction,
it reports the preview frame's delay once available, or `0` before the preview
exists or if loading fails.
The maximum value is the fixed duration when overridden, or the largest embedded
duration in the loaded animation when using source timing.

The measure's **string value is the full path and filename of the source GIF,
APNG, or WebP**, resolved against the skin directory for relative paths. It does not
return the extracted temporary frame path. Dynamic source changes update this
string value. Rainmeter samples the numeric value on measure updates; animation
playback continues independently of that sampling rate.
In a dynamic String meter, `[MeasureAnimate:0]` displays the numeric delay with
no decimal places; `[MeasureAnimate]` displays the source path.

Commands (case insensitive):

```ini
LeftMouseUpAction=[!CommandMeasure MeasureAnimate "Start"]
LeftMouseUpAction=[!CommandMeasure MeasureAnimate "Pause"]
LeftMouseUpAction=[!CommandMeasure MeasureAnimate "PauseResume"]
LeftMouseUpAction=[!CommandMeasure MeasureAnimate "End"]
```

`Start` always starts over at frame 0 and resets the repeat count, even when
the animation is already playing or paused.
`Pause` only pauses; repeating it never resumes playback.
`PauseResume` toggles between pausing and resuming. It retains the displayed frame
and repeat count; resuming waits one full
duration for that frame before advancing, using its embedded delay when Speed=0.
`Pause` and `PauseResume` have no effect before playback starts, after `End`, or after natural
completion; use `Start` to start over in those states.
`End` immediately interrupts playing or paused playback, cancels any pending
frame update, resets the repeat count, and displays frame 0. It wakes the worker
without waiting for the current frame delay, even with a long Speed interval.
Natural completion leaves the last frame displayed.
Loading a source happens asynchronously, including creation-time preloading.
The first frame is displayed as soon as it is extracted, while the remaining
frames load in the background. Start received during extraction queues playback;
without Start, completed extraction leaves the plain first frame still.
With `DisplayLoading=1`, it displays a separate `loading.png` preview with **Loading...**
superimposed in fixed 12-pixel, normal-weight text in the preview image, over a compact translucent dark panel
in the center. This annotation is
drawn into the preview PNG by the plugin; no extra String meter is required.
`DisplayLoading=0` is the default and uses the plain first frame,
avoiding a flicker of Loading... on small animations. The option can be changed
dynamically without restarting extraction. The actual animation frames remain
unmodified. When extraction completes, the plain first frame is displayed (and
playback begins only if Start is pending), and the
annotated preview is deleted in the background. `Start` received while loading remembers the request and starts
playback when the frames are ready. `Pause` pauses that pending playback request;
`PauseResume` toggles it, and `End` cancels it. Extraction may continue in the background so
the frames remain available for a later `Start`.

A failed creation-time extraction logs once. Later `Start` commands each retry
once and report an error only if their attempt fails. A failure during an
in-flight extraction with Start requests is reported once per requested Start.
A changed `ImageName` loads the new source normally and logs a failed load once.

The Image meter is cleared when changing sources or when extraction fails, so
it does not keep trying to display deleted temporary frames.

For weather skins with an enabled Animate measure, put `FinishAction=[!CommandMeasure MeasureAnimate "Start"]`
on the WebParser parent. That single command reads the newly parsed icon code;
no child WebParser updates, initially disabled Animate measure, or
`DynamicVariables=1` are required. Do not issue an earlier refresh-time `Start`
if the filename depends on data that has not arrived yet. An explicit `Start`
with an empty or invalid filename still reports a source error. If dynamic
updates are enabled, a later valid source can resume a pending Start;
`End` cancels that pending request.

If extracted frames are deleted externally while the skin is running,
Animate detects the missing current frame on its next display or measure
update, stops playback, and clears the Image meter. It reports once for that
`Start` and waits; a new `Start` rebuilds the frames from the source animation.
This also works with long frame delays, without waiting for that delay to expire.
Native Rainmeter validation on November 6, 2026 used 500 skin updates at 10 ms:
three `Start` commands with an extension-only `.webp` path produced exactly
three source errors and no Image meter errors, including a valid-to-invalid
source change. A separate test deleted the active `Temp` folder with a 30-second
frame delay and produced exactly one error. Both x64 and Win32 regression
suites also passed retry, recovery, deferred cleanup, and external-deletion
checks. Results: `tests/missing-source-results.json` and
`tests/deleted-frames-results.json`; reproduce with `tests/VerifyMissingSource.ps1`
and its `-DeleteFrames` switch.

## Embedded frame timing (`Speed=0`)

All three formats store a duration for each frame; durations may vary within a file.
With `Speed=0` (the default when omitted), Animate reads these durations once during extraction and schedules
each displayed frame using its own delay. A positive Speed overrides them all.

- **GIF:** delay is stored in hundredths of a second. A value of `8` means
  **80 ms**. [GIF specification](https://giflib.sourceforge.net/gifstandard/GIF89a.html)
- **APNG:** delay is stored as a fraction of a second:
  `1000 × delay_num / delay_den` gives milliseconds.
  [APNG specification](https://www.w3.org/TR/png/)
- **WebP:** each `ANMF` frame stores its duration directly in milliseconds.
  A value of `80` means **80 ms**.
  [WebP container specification](https://developers.google.com/speed/webp/docs/riff_container#animation)

For APNG, a zero denominator is treated as `100`, as specified by the format.
Fractional milliseconds are rounded to the nearest whole millisecond. A zero
delay in any supported format is clamped to the minimum playback duration of **10 ms**;
a GIF frame with no delay metadata uses **100 ms**. These bounds avoid a busy
loop. A worker thread sleeps until each frame's deadline using a condition
variable, with no polling. Variable frame delays use the same worker thread.
The last frame's delay also elapses before completion or looping.

The example starts with source timing enabled and provides an **Auto** button
to restore `Speed=0` after using its fixed-speed buttons.
It preloads and displays frame 1 on refresh; click **Start** to begin playback.
Its **GIF**, **APNG**, and **WebP** buttons switch between the bundled samples.
The WebP sample is `@Resources\DancingBanana.webp` (8 frames, 4,764 bytes),
linked from [Google's WebP FAQ](https://developers.google.com/speed/webp/faq#why_should_i_use_animated_webp).
See [sample attribution](examples/Animate/@Resources/SOURCES.md).

With `DynamicVariables=1`, Rainmeter rereads options on measure updates. After
changing variables or options, use `!UpdateMeasure MeasureAnimate` to apply them
immediately. An unresolved section-variable input remains dormant until Start,
even if dynamic updates are enabled. This is optional for changes between Start
commands; `Start` itself always rereads the current options. A new source is
extracted and reset to frame 0, retaining whether
playback was running or paused. Changing Speed restarts the current interval;
changing Loop keeps the current position and number of completed repeats.
Changing the source filename or refreshing the skin also allows retrying a
failed extraction or reloading a file replaced in place.

Playback runs on a per-measure worker thread, independent of skin Update.
It advances the playback position using a steady clock and sleeps between
frame deadlines. While paused, stopped, or finished, it waits indefinitely
without polling. Commands and dynamic options wake it through a condition
variable. Finalization wakes and joins this playback worker promptly.

Extraction and temporary-file deletion run on a separate background worker at
below-normal thread priority. Creation or a changed source queues a request and returns
without reading or decoding the animation. The extraction worker never holds
the playback/UI mutex while decoding or writing frames. Changing sources cancels
the old request; stale results and errors are discarded. Codec operations,
frame processing, image writing, and APNG parsing have cancellation checkpoints.
GIF frame metadata is read on demand, and oversized animations are rejected
before writing their frame files.

Closing or refreshing the skin cancels extraction and queues cleanup without
waiting on the UI thread. The background worker retains the DLL until it has
finished canceling and deleting temporary files, so unloading the measure is
safe even if a codec operation is still finishing. Only UI messages transfer a
completed extraction or error back to Rainmeter; all Rainmeter API calls remain
on the UI thread. Each measure has at most one extraction in progress.

The worker posts a message to the UI thread to send `!SetOption "MeterName"
ImageName "frame.bmp"`, `!UpdateMeter`, and `!Redraw`. All Rainmeter API calls
stay on its UI thread. If a skin update blocks the UI, playback timing continues
on the worker; at most one display message is queued, and the Image meter shows
the latest frame when the UI is available. Rendering itself must wait for the
UI thread, so frames may be skipped visually during a long skin update.
Images are decoded once in the background, and Rainmeter loads the extracted BMP files
for display. Large images or very short intervals can increase display work.

Version **1.8.0** stores frames in the Windows temporary directory returned by
`GetTempPathW`, normally `%TEMP%`. Each extraction has its own folder:

```text
%TEMP%\Rainmeter-Animate-{GUID}\frame-0.bmp
```

Frames are full-canvas, uncompressed 32-bit BMP V5 images with explicit alpha
masks. The annotated first-frame preview is `loading.png` in the same folder.
The skin's `@Resources` directory is no longer created or used for new frames.

Every generated frame and loading preview is protected by an open file handle.
The handle permits readers such as Rainmeter but denies writing and deletion;
normal delete, rename, overwrite, and recursive cleanup attempts fail while the
animation needs the files. Protection starts when the file is created and is
retained continuously through encoding and playback. Pausing or ending playback
retains the frames for a later Start. There is no polling thread for these locks.
The cost is one handle per frame, plus the preview and ownership marker.

The loading preview is unlocked and removed on the background worker after the
Image meter has switched to a real frame. Source changes, refresh, and unloading
release all remaining file handles and delete the extraction's own files and
folder on that worker. Windows Temp itself is never removed. Cleanup never
recursively traverses a user's directory or changes file permissions.

These locks protect against ordinary file access, including normal elevated
cleanup. They cannot protect against a tool that terminates Rainmeter, forcibly
closes its handles, uses a kernel driver, or removes files after a reboot.
Windows automatically releases the handles if Rainmeter exits or crashes.

The crash recovery added in **1.7.0** is retained. Before extraction, Animate
checks Windows Temp and the skin's legacy `@Resources\Temp` folder for marked,
unlocked orphan extraction folders. Recovery requires a valid GUID folder name,
the exact `.animate-owner` signature, and an available exclusive marker lock.
It preserves active extractions, including those in other Rainmeter processes.
Only generated frame files, `loading.png`, and the marker are removed; folders
with unexpected contents, missing/invalid markers, or directory links are left
alone. Legacy `@Resources` is preserved; its `Temp` folder is removed only when
empty. Versions **1.5.0–1.7.0** used that skin-local storage location.

Local 1.8.0 validation on November 6, 2026:

- x64 and Win32 suites passed GIF/APNG/WebP decoding, protected WIC reads,
  blocked delete/rename/overwrite attempts, preview protection, cancellation,
  source switching, legacy orphan recovery, and the 235-frame GIF.
- Thirty repeated extractions returned to their starting handle counts on
  both architectures (108/108 on x64 and 126/126 on Win32 in that run).
- In native Rainmeter, recursive cleanup attempts against an isolated test
  Temp tree left all eight frames intact and produced zero Rainmeter errors
  across 500 skin updates. All frame hashes remained unchanged.
- Force-terminating only the isolated test process released its file locks;
  restarting recovered the orphaned folder. Normal skin unload also released
  the locks and removed the frames.

Results are recorded in `tests/protected-frames-results.json`,
`tests/cleaner-protection-results.json`, and `tests/protected-cleanup-results.json`.
These are direct file-operation tests. In subsequent manual testing on
November 6, 2026, the user ran FCleaner, Wise Disk Cleaner, Windows Disk Cleanup,
and Microsoft PC Manager. All four completed without problems or warnings
about the protected files and could not delete the active folders or frames.
The user also confirmed that exiting Rainmeter normally cleaned them up and
restarting Rainmeter recreated the frames.

Large-file regression check (November 1, 2026): a 715 × 584 pixel `A.gif` with
235 frames loaded in about **2.5–2.8 seconds**, with its annotated preview
appearing in about **90–110 ms**, in concurrent native x64/x32 regression tests.
Extraction continued in the
background. A separate **20-second BMP test in running Rainmeter** loaded the
animation in about **2.3 seconds** and observed the
preview, all 235 extracted frames, and deletion of the preview after loading.
Rainmeter answered **171 UI responsiveness probes with no timeouts**; the
slowest response was **105.91 ms**. Other skins remained running. These are
observations on the development machine, not timing guarantees.

GIF transparency, offsets, and disposal are composited into full-canvas BMPs.
APNG additionally supports SOURCE/OVER blending, BACKGROUND/PREVIOUS disposal,
and an excluded default poster image. WebP supports lossy and lossless frames,
alpha, frame offsets, SOURCE/OVER blending, and background disposal through
Google's statically linked libwebp decoder. WebP decoding runs on the same
background loader and publishes the same first-frame preview; playback still
uses the extracted BMPs, so no WebP decoding occurs during playback.
Limits: 256 MiB input, 16 megapixels per
canvas, 10,000 frames, and 1 GiB of cumulative decoded frame pixels. Decoder
errors appear in Rainmeter's log. Meter names and temporary paths containing
quotes, square brackets, or newlines cannot be used in generated bangs.
WebP's cumulative source duration is additionally limited to 2,147,483,647 ms
(about 24.9 days) because libwebp uses signed 32-bit animation timestamps.
Static WebP files are rejected, as are nonanimated PNGs.

## Building

Build `PluginAnimate.vcxproj` with Visual Studio's C++ tools and Windows SDK,
using `Release|x64` or `Release|Win32`. Keep this folder under the Rainmeter
plugin SDK's `C++` directory: the plugin references the local SDK at
`../../API/RainmeterAPI.h` and its matching `API/x64` or `API/x32` library.
The SDK is not bundled.

Version 2.3.0 retains the 2.2 playback behavior and updates build hardening.

Release builds keep read-only data (`.rdata`) separate from executable code
(`.text`) and enable Control Flow Guard in the compiler and linker. ASLR and
DEP are also enabled explicitly. These are build hardening settings; they do
not establish that antivirus vendors will classify the resulting DLL as clean.

After building both architectures and copying their DLLs into `Releases/x64`
and `Releases/x32`, run `python tools/PackageRelease.py` to build and verify the
versioned RMSKIN in `output/release`. `--output` selects another destination.
The installer includes both plugin architectures, the Animate example and its
three sample formats, documentation and license notices. Minimum Rainmeter is 4.5.

The included libwebp **1.6.0** decoder sources compile directly into `Animate.dll`
through `third_party/WebP.props`; no additional dependency setup is required.
Its provenance and license notices are in [third_party](third_party/README.md).
Binary distributions must retain the libwebp notices provided in
`Releases/WEBP-NOTICES.txt`.

Version 2.2.0 validation on November 10, 2026: x64 and Win32 regressions
verify a full preload with an early loading preview, a still first frame after
completion, Start using the same cached animation without another extraction,
and Start/End during extraction retaining the same load request. Disabled,
Paused, deferred inputs, source-error budgets, timers, and cleanup remain covered.
The 235-frame large GIF showed its annotated preview in 151 ms without Start;
full preloading finished in 3.80 seconds while 239 UI heartbeats were processed.
Creation returned in 3.95 ms. Start then used the existing frames immediately.
These are local test measurements, not timing guarantees for other animations.
Native Rainmeter checks confirm complete preloading before Start, no autoplay,
WebParser enable/unpause/start, bounded source errors, and frame-file protection.

Version 2.1.0 validation on November 10, 2026: both x64 and Win32
regression suites passed, including disabled and paused creation with zero animation-option
reads, no workers or image output, immediate Enable/Start, and disabling/host-pausing active
playback. Native Rainmeter tests verified disabled and paused valid and missing literal
paths stay silent, and two real WebParser FinishActions enable, unpause, and start without
DynamicVariables or extra child updates. First-frame-only GIF/APNG/WebP extraction (including APNG poster exclusion),
creation/prefetch and missing-source log regressions also passed. The 235-frame large GIF displayed its initial frame in 47 ms. After Start,
full extraction took 3.81 seconds and its loading preview arrived in 92 ms
while the UI continued processing messages. These are local test timings.

The 2.0.0 startup regressions verify creation-time option reads, full extraction
and a still first frame before Start, deferred section-variable inputs,
creation-time error reporting, explicit retries, and repaired-file recovery.
The native `tests/VerifyWebParserStart.ps1` test checks two parent WebParser
downloads with a Start-only FinishAction, no child updates and no DynamicVariables.
`tests/VerifyCreation.ps1` checks the new prefetch and creation-error behavior
in native Rainmeter.

Version 2.0.0 validation on November 10, 2026: both x64 and Win32 regression
suites passed, including the 235-frame GIF, deferred inputs, explicit retries,
and protected-file cleanup. Native Rainmeter confirmed complete prefetch and
a still first frame before Start, silent extension-only placeholders, bounded
creation errors with no Image meter errors, and two real WebParser FinishAction
updates without DynamicVariables or child updates. Results are in
`tests/creation-results.json`, `tests/webparser-start-results.json`, and
`tests/missing-source-results.json`.

`tests/Tests.vcxproj` exercises GIF/APNG/WebP pixels, timing, transparency,
blending/disposal, cancellation, malformed inputs, playback commands, and cleanup.
Run its executable from the repository root. The committed fixtures need no
Python dependencies; regenerating WebP fixtures uses Pillow as described in
`tests/generate_webp_fixtures.py`.

Version 1.4.0 validation (November 1, 2026): the native x64 and Win32 regression
suites passed, including WebP alpha, offsets, blending/disposal, embedded
timing, command behavior, source switching, cancellation, and rejected inputs.
A five-second test in running Rainmeter extracted all eight DancingBanana
frames, observed the preview and its cleanup, and recorded **43 UI responses,
zero timeouts**, with a **34.84 ms** maximum response. Readiness was observed
after **2,329 ms**, including bang dispatch and polling overhead; this is not a
decoder-only extraction benchmark. Full results are in
`tests/live-webp-results.json`.

## Extraction performance

Version 1.2.0 uses uncompressed BMP V5 frames and skips unnecessary alpha
conversion for fully opaque pixels. A standalone comparison using the same
235-frame `A.gif` measured:

| Frame output | Extraction time | Temporary frame files |
| --- | ---: | ---: |
| Previous PNG implementation | 12.0–13.1 seconds | 164 MiB |
| BMP V5 with optimized alpha conversion | 1.6–1.9 seconds | 374 MiB |

This trades temporary disk space for lower encoding CPU use and faster startup.
Decoded pixel checksums matched for every frame. A separate alpha fixture
verified transparency values of 0, 64, 128, and 255.

## Measured CPU use

These CPU results were recorded with the earlier PNG-frame implementation.
They have not been remeasured with BMP frames.

Measured on October 31, 2026 using 64-bit Rainmeter and the installed Animate
example: one 125 × 125 pixel, eight-frame GIF, `Speed=0` (embedded timing), and
`Loop=-1`. Other active skins remained running. The machine exposed 16 logical
processors.

These measurements used the original locally sourced loading GIF from development.
The publicly distributed example uses a reproducible replacement generated by
`examples/generate_loading.py`; the measurements have not been repeated with that
replacement or with the included APNG.

Four nominal 30-second samples were taken in paused / playing / playing / paused
order, with two seconds to settle before each sample. Windows process CPU time
and process CPU-cycle counters were read at each sample's endpoints. Results
below aggregate both samples for each state using their actual elapsed times.
CPU percentages represent total machine capacity across all 16 logical
processors, rather than a percentage of one core.

| Animate state | Rainmeter average CPU | CPU time per elapsed second | CPU cycles per elapsed second |
| --- | ---: | ---: | ---: |
| Paused | 0.42% | 66.76 ms | 256 million |
| Playing | 0.69% | 110.14 ms | 402 million |
| Estimated added playback cost | **0.27 percentage points** | **43.37 ms** | **146 million** |

The added cost is the playing measurement minus the paused baseline. It includes
the animation worker, Image meter image loading, and skin rendering; it is not
a measurement of the worker thread alone. Other skins and normal system
variation can affect the difference. This measures ongoing playback after
extraction, not initial frame extraction, and is not a performance guarantee for
other files, frame rates, skin configurations, or hardware. CPU-cycle counts
are machine-specific counters and are not converted into elapsed time.

Version **2.3.0** checks the measure's `Disabled` and `Paused` flags before reading any
animation options. With `Disabled=1` or `Paused=1`, creation does not resolve `ImageName`,
create workers, extract frames, log source errors, or send a first frame.
Commands received while disabled or paused do not initialize playback. Clear the
corresponding host flag first:

```ini
FinishAction=[!EnableMeasure MeasureAnimate][!UnpauseMeasure MeasureAnimate][!CommandMeasure MeasureAnimate "Start"]
```

The SDK requires reading the `Disabled` and `Paused` control flags themselves; all animation
options remain unread until enabled. Enable followed immediately by Start
works without `DynamicVariables=1` or an intervening update. Disabling or host-pausing active
playback stops further frame output when its next display/load callback runs;
a later enabled, unpaused Start begins again at frame 1. These host flags are
separate from Animate's `Pause` and `PauseResume` commands, which still retain
the current playback position.

An enabled, unpaused measure reads all animation options when it is created.
If `ImageName` resolves to an existing animation, full extraction begins on the
background worker. The first composited frame is displayed as soon as it is
ready, with the small Loading... overlay if `DisplayLoading=1`. Extraction
continues without blocking skin updates. When complete, the overlay disappears
and the plain first frame remains still. `Start` plays these cached frames
without another extraction. If Start arrives while extraction is in progress,
it queues playback without restarting the extraction.

If a missing filename contains section-variable syntax such as `[MeasureIcon]`,
Animate instead waits silently for `Start`: no extraction, runtime workers,
Image meter commands, or repeated option reads. This supports WebParser values
that do not exist yet. A resolved filename of only `.webp`, `.apng`, or `.gif`
(case insensitive, including within a folder path) also waits silently. This
covers empty icon names supplied through `#VariableName#` as well as section
variables, and literal extension-only placeholders. An existing corrupt or unsupported file reports an error during extraction,
even when its name contains a section variable. Missing literal paths
and empty literal filenames also report an error during creation and stop trying.
Every explicit `Start` while enabled and unpaused reads the current options and resolves section variables
again, even without `DynamicVariables=1`. It retries a failed file once, so a
repaired file at the same path can recover. Skin updates never retry an
unchanged failed source.
