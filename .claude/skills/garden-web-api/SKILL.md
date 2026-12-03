---
name: garden-web-api
description: Reference for the garden HTTP server (web_server.py) — the JSON API (/api/state, /api/override, /api/cancel, /api/valve, /api/port, /api/alloff), the static single-page UI in website/index.html (Schedule / Manual / Setup / Test tabs), and the checklist for adding an endpoint end to end. Load when editing web_server.py, the routes in garden_server.py main(), website/index.html, or when calling the running daemon with curl.
---

# Web server, JSON API and UI

`garden_server.py` runs the valve monitor thread **and** the HTTP server in one process. There's no PHP, Apache or separate command port.

## Server (`web_server.py`)

- `WebServer(port, static_dir, get_routes, post_routes)` is a `ThreadingHTTPServer` on `0.0.0.0`. It uses only the standard library.
- Port: 80 on the Pi and 8080 on Windows. Override it with the `GARDEN_HTTP_PORT` env var.
- Static files are **whitelisted** in `STATIC_FILES` (`/`, `/index.html`, `/favicon.ico` → `website/`). Add new static files there; there's no directory serving.
- `GET /api/<name>` → `get_routes[name]()` → JSON.
- `POST /api/<name>` needs `Content-Type: application/json` (otherwise 415). This blocks cross-site form posts. The body must be a JSON object and is passed to `post_routes[name](body)`. The reply is `{"message": <str>}`.
- If a handler raises `ValueError`, the response is **400** `{"error": msg}`. Any other exception is 500 and is logged with its traceback. Unknown routes give 404.
- Every POST is logged at INFO (`[web]`). Access logs go to DEBUG.
- There's no authentication. Anyone on the LAN can control the valves, so don't port-forward it to the internet as it is.

## Endpoints (routes are defined in `main()` in `garden_server.py`)

| Method & path | Body | Result |
|---|---|---|
| `GET /api/state` | none | `{now, num_valves, gpio_map, config_path, monitor:{tick_age, ticks, alive}, config:{valves:[{id, name, suspended, schedule:[{days, start, duration}]}]}, overrides:[{valve_no, start_time, duration, left}], valves:[4 × bool/null] (actual), targets:[4 × bool/null] (requested), queue:{capacitor:{volts, required, supply, ready, ready_in}, charge_time, current:{kind, valve, open, port, reason, phase, eta, ready_in?}, pending:[{…, eta}], history:[{…, finished}]}, ports:[8 × bool/null]}` |
| `POST /api/override` | `{"valve": 1-4, "sec": 1-10800}` | Starts a manual run (`ValveMonitor.add_override`). |
| `POST /api/cancel` | `{"valve": n}` | Removes that valve's manual runs. |
| `POST /api/valve` | `{"valve": n, "name": str, "schedule": [{"days": [1-7], "start": "HH:MM", "duration": sec}]}` | Replaces that valve's name and full schedule, then saves the config file (`ValveMonitor.update_valve`). Validation errors are 400 with a message suitable for the UI. See `garden-schedule`. |
| `POST /api/suspend` | `{"valve": n, "suspended": bool}` | Suspends/resumes that valve's schedule (rain pause), saved in the config file. |
| `POST /api/port` | `{"port": 0-7, "action": "on"\|"off"\|"pulse", "sec": ≤10}` | Raw port test. A `pulse` on a power (even) port is **queued** in the drive queue, because it uses the capacitor. `on`/`off`, and pulses on direction ports, happen immediately but are refused (400) while the queue is busy. |
| `POST /api/alloff` | `{}` | Turns all 8 ports off. |

- `valves` is the actual driven state and `targets` is the requested state (`null` = unknown since startup). They differ while a drive is queued or running. `queue.current.phase` is one of `charging` / `selecting` / `pulsing` / `releasing`. ETAs are seconds until each command is expected to finish. `ports` is read back from GPIO (True = relay on / pin low, `null` = not exported).
- `monitor.tick_age` stays under about 1 s, because drives run on the queue thread. `alive` is false if the monitor thread died.

curl examples:
```
curl http://pi/api/state
curl -X POST -H 'Content-Type: application/json' -d '{"valve":2,"sec":300}' http://pi/api/override
```

## UI (`website/index.html`)

A single static page. There's no build step and no external libraries.
- Tabs switch by URL hash: `#schedule`, `#manual`, `#setup`, `#test`. Valve names come from `state.config`, through the `valveName(v)`/`valveTitle(v)` helpers, and are shown on every tab.
- It polls `/api/state` every 2 s, every 1 s while the queue is busy or the capacitor is charging, and every 30 s when the tab is hidden. and re-renders from JSON. Actions call `post(api, body, button)`, which shows a toast with `message`/`error` and refreshes.
  - **Activity panel** (above the tabs, on every page): the current drive with its phase, a charge countdown and the reason; a capacitor bar (`volts / supply`, with a marker at `required`); the pending queue with ETAs; and a collapsible "Recent drives" list. It gets a blue outline while busy. On the Manual tab, a valve whose target differs from its actual state shows a blinking "Opening…"/"Closing…" badge.
  - **Schedule**: a "Rain pause" card with a Suspend/Resume button per valve, then one row per config entry (valve, days, start, duration; suspended valves are greyed). The table is read-only and links to Setup. Manual cards also show a "Schedule suspended · Resume" strip.
  - **Setup**: a valve sidebar (a vertical list at ≥640 px, a horizontally scrolling chip row on phones), plus an editor for the name and watering times. Each time has 7 day toggles and "Every day", a start `<input type=time>`, a minutes field and remove. Edits go into a local `draft` (days always explicit 1..7, minutes rather than seconds). `isDirty()` compares it against `saved`. Save posts `/api/valve` and reloads the draft from the new state. Revert, a confirm before switching valves with unsaved changes, and a `beforeunload` warning protect edits. Validation messages update in place (`entryProblem`), and the polling never rebuilds the editor while it's dirty or focused. Changes saved elsewhere are picked up when the editor is idle.
  - **Manual**: one card per valve with its Open/Closed badge, remaining time and Stop for an active run, 1/5/10/30 min presets, and a custom minutes field. The tab isn't re-rendered while that field has focus.
  - **Test**: per solenoid, power and direction rows showing port, GPIO, live state and On/Off/Pulse 1s, plus "All ports off".
- Buttons are wired by event delegation on `data-api`. Their `data-valve`/`data-sec`/`data-port`/`data-action` attributes become the JSON body.
- Mobile-first: viewport meta, 44 px tap targets, and dark mode through `prefers-color-scheme` (the colours are CSS variables on `:root`).
- Offline and "scheduler stopped" banners come from fetch failures and `monitor.alive`.

## Adding an endpoint: checklist

1. Put the logic in a function or `ValveMonitor` method that returns a message `str` (for POST) or JSON-able data (for GET). Raise `ValueError` for bad input. Use `as_int(body, key)` and `check_port()` from `garden_server.py`.
2. If it touches `override_list`, take `monitor.lock`. Never hold the lock during a valve drive.
3. Register it in `get_routes` / `post_routes` in `main()`.
4. In the UI, add a button with `data-api="<name>"` and data attributes for the body, or call `post()` directly. If it changes state, include the new state in `/api/state`.
5. Test on Windows with `python garden_server.py` (it uses `gpio_nt` + `test.cfg` on port 8080), then open http://localhost:8080 or use curl.
