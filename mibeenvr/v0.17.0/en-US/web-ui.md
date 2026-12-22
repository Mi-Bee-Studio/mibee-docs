# Web UI Tour

> Applies to MiBeeNvr v0.17.0

The MiBee NVR web interface is organized into five top-level pages (Surveillance, Devices, Recordings, Dashboard, Settings) plus the single-camera live page and the playback detail page. This page is a feature cheat sheet; step-by-step configuration lives in the dedicated guides.

![Surveillance grid](images/surveillance.webp)

## Surveillance (Home)

The default page after login — a live multi-camera grid:

- **Header controls**: the **Smooth / HD** quality toggle for the whole grid, **Configure** (opens the camera picker), and photo-wall settings on the right; "Smooth" rides the camera's [sub-stream](sub-stream.md) (default), and cameras without one silently fall back to the main stream
- **Per tile**: camera name, live badge, playback protocol (WebCodecs / MJPEG, etc.), and a **health score**
- **Tile controls**: unmute (cameras with audio) and fullscreen
- **AI overlay**: with [browser-side AI detection](ai-detection.md) enabled, detection boxes draw directly on the feed
- **Click a tile** to open that camera's live page

The **camera picker** (opened from Configure) manages the surveillance wall by group:

- The top shows the selected-tile chips (numbered in order, removable with ×) and a "drag a tile to reorder" hint
- **Camera selection**: a search box filters by name / group; **Online only** hides offline cameras by default (selected offline cameras stay visible so you can deselect them); cameras are organized into [group](#devices) sections with counts, and **Add group** fills the remaining grid slots with that group's cameras in order
- **Display & photo wall**: preview count (4 / 6 / 9 / 12 / 16 — tiers clamped by the device budget; greyed-out tiers require raising the HLS preview budget under Settings → Streaming, which applies immediately), photo wall and rotation (available above 4 tiles)
- **Layout storage**: layouts can live in browser cache (per device) or the NVR database (shared across devices); up to 3 "saved walls" can be stored and restored at any time

![Camera picker](images/surveillance-picker.webp)

### Photo wall

Above 4 previews the configure panel gains a **photo wall** switch: the first tile enlarges to a 2×2 featured view and the remaining small tiles fill the leftover space (small tiles stay on the [sub-stream](sub-stream.md), so total decode load does not change).

- **Layout**: template chips render live mini previews at the current camera count — featured tile in a corner / center / dual / triple; templates needing more cameras are greyed out
- **Rotation**: rotate the featured tile every 30s / 60s / 300s; hovering the featured tile pauses it; "Off" is static
- Rotation pauses automatically while any tile is expanded or the configure panel is open; the preference is stored per browser

In HD mode above 4 previews, only featured tiles use the main stream; the rest stay on sub-streams. Refreshes suspend while the grid is hidden and resume on return; `/flow` polling drops to half frequency, and route keep-alive suspension further reduces idle load.

> H.265 cameras play in the browser via WASM decoding — no HTTPS or plugins needed; see [Streaming Protocol Selection](streaming.md).

## Devices

Full device lifecycle management (the page is titled "Device Management"):

![Device Management](images/cameras.webp)

- **Header**: active / archived device counts, with a **search box** (name, group or address), a view switch, and **+ Add Device** on the right
- **Add Device**: the menu offers **Scan Devices** (ONVIF / Xiaomi auto-discovery), **Add manually** and **New Group**; adding runs a guided flow — step 1 picks the connection type, step 2 asks only for the fields that protocol needs (name, protocol, group, encoding, recording mode, …), step 3 finishes
- **Filters**: Active Devices / Archived tabs, category chips (All / Cameras / Thermal / Pickups) and group filters

| Action | Description |
|---------|-------------|
| Scan Devices | ONVIF / Xiaomi auto-discovery, see [ONVIF Auto-Discovery](onvif-discovery.md) |
| Add manually | guided add for any protocol (RTSP, HTTP JPEG, ONVIF, Xiaomi, SRT/WHIP/RTMP ingest, GB28181) |
| Start/Stop switch | temporarily disable / re-enable a camera (config and recordings kept) |
| Restart | disconnect and reconnect the camera |
| Live | open the live page |
| Activate | some GB / ONVIF devices need activation first |
| Archived | archived old cameras (replaced devices, record keeping) |
| New Group | create groups to organize cameras — drag cards between groups; rename / delete / reorder from the group header |

Cards show the run state (recording / live-only / stopped / reconnecting / unreachable) plus protocol and codec tags.

One camera per stream: submitting the same RTSP / HTTP URL, the same lens of the same Xiaomi device, the same GB28181 channel or the same push stream key again is refused with "A camera with this address already exists" instead of creating a second entry. A device that auto-discovery already enrolled as "Pending Activation" should be **activated** with its credentials rather than added again by hand; to switch it to another protocol, archive the pending camera first.

### Camera Groups

When the fleet grows, keep it organized:

- **New Group** in the toolbar creates an empty group
- Group headers **collapse / expand** on click (state persists across reloads), the pencil icon **renames inline** (member cameras follow), and the trash icon **deletes** the group (members fall back to "Ungrouped")
- **Drag camera cards** between groups (empty groups show a dashed drop zone) and **drag group headers** to reorder; "Ungrouped" always sits last
- The edit form's **Group** field (basic-info section) accepts a new name or picks from existing groups; leave it empty for ungrouped

The edit form is organized into collapsible sections; beyond basic access settings these include:

- **[Recording mode](adaptive-recording.md)**: continuous or adaptive (motion-aware) — the latter carries audio-trigger and ambient-audio options
- **[Sub-stream](sub-stream.md)**: ONVIF sub-stream auto-discovery or a manual sub-stream RTSP URL
- **Storage**: assign this camera its own recording root and enqueue [background migration](storage-management.md) for its history
- **GB cascade**: whether to expose this camera to the upper platform, and whether to cascade its sub-stream

## Recordings

The search-and-playback center with three views:

- **Timeline** (default): one track per camera for the day, AI events overlaid as markers and a merged lane, timelapse samples / merged timelapse segments drawn as bars (click a timelapse bar to play); click / drag to position playback. Ctrl/⌘ + wheel zoom, Shift / middle-drag pan, presets and the overview strip make short events easier to inspect — see [Recording & Playback](recording-playback.md#timeline-view)
- **List**: segment details (format, duration, size, merge status) with multi-select delete
- **Timelapse**: dedicated timelapse view

The top offers a calendar (recording counts per day), type filters (Video / Timelapse / MJPEG / Audio / AI markers), camera, **AI detection** (person / vehicle), **activity** (motion / static / scene-cut, plus a minimum activity score), and keyword search. See [Recording & Playback](recording-playback.md).

![Recordings timeline](images/recordings.webp)

## Dashboard

Operations at a glance, ordered by content priority:

- **Attention summary & KPI resource cards**: the top flags devices needing attention (e.g. "N devices offline"); the system-status card below shows CPU, memory, total storage, network rates and cumulative traffic
- **Camera Status**: each row shows health state, segment count, storage usage and health score (sortable headers, plus a **Problems only** filter); expand a row for the link-diagnosis tree
- **Tabs**: **Storage trend** (default): a stacked daily-write chart per camera (custom SVG) — **the legend doubles as a camera selector** (click to isolate / toggle / click again to restore), each bar independently sorted by that day's write volume, hover a segment for the day's breakdown, one click flips the sort direction; plus a per-camera storage card. **Health history**: camera health-event timeline. **Transcoding history**: transcode job log. **AI Events**: detection events from both the server-side MiBeeVision integration and the browser-side ONNX detector (the latter carries a distinct "Browser AI" badge) — filter by camera, event type and source; each event can **jump to the matching recording moment**. Visible when MiBeeVision is configured or browser AI detection is enabled
- **Other cards**: remote-access link status and log, browser AI detection hint, resource tier (CPU concurrency / cache / memory budgets), and system health with an anonymous performance-sampling switch

![Dashboard](images/dashboard.webp)

> Each row of the camera-status card expands into a **link-diagnosis tree** (capture source → hub → recording / live consumers / health / relay / sub-stream) — green = active, gray = idle, orange = anomalous, red = heavy frame loss. See [Observability](observability.md).

## Settings

Settings uses a task-oriented grouped navigation (6 groups, 15 pages) with deep links (e.g. `#/settings/ai`) and lazy mounting:

| Group | Pages |
|-------|-------|
| **General** | General (timezone, Web UI port, frontend preferences, self-signed HTTPS), About |
| **Storage & Recording** | Storage (recording location, cleanup policy, WebDAV, S3 object storage), Recording & Processing (merge policy, transcoding) |
| **Devices & Protocols** | Camera Access (auto-discovery), GB28181, Doorbell |
| **Network, Sharing & Remote** | Streaming (RTMP / SRT / RTSP outputs, HLS preview budget), Remote Access (P2P and phone QR binding), DLNA |
| **Intelligence & Alerts** | AI Detection (browser-side detection + MiBeeVision integration + per-camera config), Notifications |
| **Security & Administration** | Users & Roles, Audit Log, Backup & Restore |

![Settings](images/settings-overview.webp)

- **Live config reload**: settings saved from the web UI apply in-process — timezone, cleanup, WebDAV, transcode workers, Vision, notifications, DLNA, doorbell, RTMP / SRT / RTSP outputs, FLV, TLS, GB28181 SIP, S3 offload, merge and more; items that still need a restart are labeled in the UI (e.g. storage location, Web UI port). **Hand-edited `mibee-nvr.yaml` still requires a restart** (no file watcher)
- The "A new version is available" badge on the nav signals an upgrade (see the [Upgrade Guide](upgrade-faq.md))

## Live Page (Single Camera)

Opened from the grid or a camera card at `#/live/{id}`:

- Large live view with protocol switching
- **Quality switcher**: switch between main / [sub-stream](sub-stream.md) when the camera has one
- **PTZ control**: pan/tilt/preset control for capable cameras (ONVIF / Xiaomi PTZ models / GB28181 channels); hold a direction to move, release to stop, with a three-step speed selector (slow / medium / fast)
- **Two-way audio**: push-to-talk back to the camera (see [Audio](audio.md))
- **Snapshot**: save the current frame
- **Camera settings**: a collapsible panel at the bottom embeds this camera's edit form — adjust access parameters without navigating away; saving silently refreshes probes without interrupting playback

## Interface Preferences

- **Theme**: light / dark / follow system (toggle top-right)
- **Language**: 中文 / English / Русский / 日本語 (toggle top-right, applies instantly)
- **PWA**: installable as a standalone app on desktop / phone home screens; the UI opens offline

## Next Steps

- [Getting Started](quickstart.md) — add your first camera
- [CLI Reference](cli.md) — command-line administration
- [Live Relay](relay.md) — push feeds to streaming platforms
