# Vixopia Chart

A single-file, browser-based dashboard that charts VIX and related market
monitor data over the trading day.

The whole app is `index.html` — no build step, no dependencies to install.
Open it in a browser and it loads.

## What it shows

Two time-synchronised line charts stacked vertically:

| Chart  | Series | Notes |
| ------ | ------ | ----- |
| Top    | `ValL`, `ValS` | Y axis is **inverted** (reversed scale) |
| Bottom | `Vix` and the components that follow it in the source data | Series are discovered dynamically, up to the `Rec` field |

Both charts share a hover cursor: hovering either one highlights the matching
timestamp in the other. Dashed vertical markers are drawn at the
**9:30 AM** open and the **4:00 PM** close, interpolated between the two
nearest samples.

## Controls

- **REFRESH** — re-fetch the source data.
- **RAW DATA** — modal showing the raw synced text, newest line first.
- **FULL/PARTIAL** — toggles the time filter. In *Partial View* (the default),
  once it is 11:00 or later in `America/New_York`, samples before `09:00:00`
  are dropped. *Full View* shows every sample.
- **Debug Info** — expands to show the first 300 characters of the last
  payload received.
- **HELP** — in-app notes on the data source and proxy.

## Where the data comes from

The dashboard reads a plain-text file (`monitor.txt`) stored in Google Drive.
Browsers cannot fetch it directly because of CORS, so requests go through a
Cloudflare Worker that acts as a read-only proxy:

    index.html  ->  Cloudflare Worker  ->  Google Drive (monitor.txt)

The constants at the top of the `<script>` block configure this:

```js
const FILE_ID       = '...';  // Google Drive file id of monitor.txt
const WORKER_URL    = '...';  // Cloudflare Worker proxy endpoint
const DRIVE_API_KEY = '';     // optional, for the direct-fetch backup
```

The worker is managed from the Cloudflare dashboard at
<https://workers.cloudflare.com/> — **Compute** -> **Workers & Pages**.

Data is fetched once automatically on page load (`window.onload`), and
thereafter only when **REFRESH** is pressed. There is no polling timer.

### The direct-fetch backup

If the worker fails, the app retries against the Google Drive API directly:

    https://www.googleapis.com/drive/v3/files/FILE_ID?alt=media&key=API_KEY

Unlike the usual `drive.google.com/uc?export=download` link, this endpoint
sends `Access-Control-Allow-Origin`, so a browser is allowed to read it
cross-origin. It needs two things:

1. `monitor.txt` shared as **Anyone with the link** — an API key alone can
   only reach public files.
2. A Google Cloud project with the Drive API enabled, and an API key.

If no key is configured the backup is skipped and says so; the worker path is
unaffected. Prefer passing the key by URL flag over committing it, and if you
do set `DRIVE_API_KEY` in the source, restrict the key to the Drive API and to
an HTTP referrer — this repository is public.

### Choosing a source

Append these flags to the page URL:

| Flag | Effect |
| ---- | ------ |
| *(none)* | Worker first, direct Drive fetch as backup |
| `?source=drive` | Force the direct Drive fetch, skipping the worker |
| `?direct=1` | Alias for `?source=drive` |
| `?source=worker` | Force the worker only, with no backup |
| `?apiKey=KEY` | Supply or override the Drive API key for this session |

Flags combine, so a direct-fetch test looks like:

    .../vixopia-chart/?direct=1&apiKey=YOUR_KEY

The status line under the buttons names whichever source answered, marking it
`(backup)` when the worker was tried first and failed. **Debug Info** lists
every source that failed and why, surfacing the Drive API's own error message
(for example `The request is missing a valid API key.`) rather than a bare
status code.

## Expected data format

One record per line. Each line needs a `HH:MM:SS` timestamp and any number of
`Name: value` pairs; the parser picks them up with a regular expression, so
field order is flexible and unknown fields are tolerated. Lines shorter than
20 characters are skipped, and a record is kept only if it carries a `ValL` or
a `Vix` value. If a line has no timestamp, the record is labelled by its index
(`P0`, `P1`, ...) instead.

## Built with

- [Tailwind CSS](https://tailwindcss.com/) (CDN) for styling
- [Chart.js](https://www.chartjs.org/) (CDN) for the charts, plus a small
  custom `verticalLine` plugin for the session markers

Both load from a CDN, so an internet connection is required even when viewing
cached data.

## Notes

- `FILE_ID` and `WORKER_URL` are committed in plain text. Anyone who can read
  this repository can call that worker endpoint and read the monitor data it
  proxies. Move them out of the source, or put access control on the worker,
  if that data should not be public.

## Sys Watch (`sys-watch.html`)

A second single-file page in this folder that charts PC health readings. It
uses the same Cloudflare Worker and the same URL flags as `index.html`, with
its own Google Drive file id (`FILE_ID` at the top of its `<script>` block).

### What it shows

- **Stat tiles** with the latest sample: CPU load, CPU performance, CPU
  temperature, memory used, `money` / `paper` process memory, fan speed, free
  space on `C:`, uptime and clock offset.
- **Seven stacked line charts** on a shared time axis and hover cursor:

| Chart       | Lines                         | Notes |
| ----------- | ----------------------------- | ----- |
| CPU load    | CPU load (%)                  | Fixed 0–100 axis, dashed limit line |
| CPU performance | CPU performance (%), low at load | Low-at-load readings are dots, as only some samples carry one |
| Temperature | CPU, chassis (°C)             | Dashed CPU limit line |
| Memory      | Memory used, pagefile used (%)| Fixed 0–100 axis; available GB in the tooltip |
| Process memory | `money`, `paper` (MB) | |
| Fan         | Fan speed (RPM)               | |
| Clock offset | Clock offset (ms) | |

Where the file carries a peak column for a reading, the peak is drawn as a
shaded band above the line and quoted in the tooltip.

- **Range selector**: `6H`, `24H` (default), `3D`, `7D`, counted back from the
  newest sample. The source file holds up to 7 days.
- **Restart markers**: a dashed vertical line wherever `uptime_h` drops.
- **Breaks**: a silence longer than 12.5 minutes between samples is drawn as
  a gap rather than joined up.
- The status line shows the time of the newest sample and turns amber when it
  is more than 15 minutes old.

### Warning levels

Set by two constants at the top of the `<script>` block:

```js
const CPU_TEMP_LIMIT_C   = 92;   // Celsius, like the data
const CPU_LOAD_LIMIT_PCT = 90;
```

A tile turns red while its latest reading is at or over the limit, and the
chart header counts the samples at or over the limit in the selected range.

### Expected data format

A CSV with a header row. `date` (`M/D/YYYY`) and `time` (`HH:MM:SS`) are
required; the remaining columns are numeric:

    date,time,fan_rpm,max_fan_rpm,cpu_temp_c,peak_cpu_temp_c,chassis_temp_c,peak_chassis_temp_c,cpu_load_pct,max_cpu_load_pct,cpu_perf_pct,low_cpu_perf_at_load_pct,mem_used_pct,mem_avail_gb,money_mem_mb,paper_mem_mb,pagefile_used_pct,c_free_gb,uptime_h,clock_offset_ms

Columns are matched by name, so their order does not matter and empty cells
are allowed. The CPU performance, process memory and clock offset charts and
tiles are hidden when the file has no values in their columns, so a file in
the earlier, shorter format still loads.

Times are plotted as written, in the monitored PC's local time.

Sys Watch loads only Chart.js from a CDN; its styling is plain CSS.
