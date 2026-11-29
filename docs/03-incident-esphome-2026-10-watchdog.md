# 03 · Incident: Task-Watchdog Resets on ESPHome 2026.10.x (In-Service Cause Found 22 Nov: the 10-Minute List Publish)

[← Back to README](../README.md)

## Symptom
Proxy boards rebooting every few minutes. The device log after each reboot shows:
```
*** CRASH DETECTED ON PREVIOUS BOOT ***
Reason: Task wdt
Crashed core: 1
PC: esp_cpu_wait_for_intr (backtrace: esp_vApplicationIdleHook → prvIdleTask)
```
Built with ESPHome **2026.10.0** on ESP-IDF **5.5.6**, ESP32-S3.

## What the data showed
- **Heap is healthy:** about 150-157 KB free, with ~100 KB blocks available, and stable right up to each reset.
- **The main loop is healthy:** loop time 18-24 ms up to the reset (spikes only at boot).
- **The backtrace is the idle task on core 1.** The watchdog fired while core 1 was idle, which points at a task starving **core 0**, where the Wi-Fi and Bluetooth stacks run, rather than at ESPHome's own loop.
- **Timing:** typically within 1-4 minutes of boot, during API/MQTT/BLE start-up activity (one boot logged `mqtt took a long time (517 ms)` and a 49 s API handshake).

## Elimination (one change at a time)

| Hypothesis | Test | Result |
|---|---|---|
| Heavy per-advertisement scanner lambda | Rewrote it (v2, [doc 02](02-scanner-v2.md)) | Still resets: **not the cause** (also crashed on v1) |
| Memory exhaustion | Debug heap sensors | Flat and plentiful: **not the cause** |
| ESPHome main loop blocking | Debug loop-time sensor | Normal until the reset: **not the cause** |
| MQTT discovery start-up burst | `discovery: false` | Still resets: **not the cause** |
| Active BLE connections | `bluetooth_proxy: active: false` on the worst board | Still resets: **not the cause** on that board |
| Board-specific (renaming, configuration) | Same signature on a second, un-renamed board running different firmware options | **Same crash:** not board-specific config |

## Upstream
The same signature (`Task wdt` in `esp_vApplicationIdleHook`, crashed core 1, ESP32-S3) is reported against **ESPHome 2026.10.0** on the ESPHome issue tracker by several users, including Bluetooth-proxy boards and boards with slow MQTT connects (e.g. esphome/esphome #21716, #21488; a similar report exists on 2026.9.1). A related report traces a stall to the BLE stack bring-up waiting on the Bluetooth task without a timeout.

## Current status: OPEN
- **Working assumption:** a regression in the ESPHome 2026.10.0 / ESP-IDF 5.5.6 Wi-Fi and Bluetooth stack under proxy load, with the worst-affected board also on the weakest Wi-Fi link (−65 to −67 dBm against −48 to −51 dBm elsewhere).
- **Impact:** short presence gaps on the affected floor; the board's discovery list resets on each reboot. No hardware risk: the watchdog is doing its job.
- **Mitigations available (not yet applied):** extend the watchdog (`CONFIG_ESP_TASK_WDT_TIMEOUT_S: "15"`); improve the board's Wi-Fi link; a serial capture to name the starving task.
- **Plan:**
  1. Compare uptime histories across active, passive and lean boards.
  2. When a fixed release lands, update **one board first**, confirm stable uptime, then roll out.
  3. Hold other upgrades meanwhile.

## Update: 48-hour comparison and 2026.10.1 (29-31 Oct 2026)

**Uptime over 48 hours (all on 2026.10.0 at the start):**

| Board | Role | Behaviour |
|---|---|---|
| Six passive boards + control room | Passive / no BLE | Stable (~45 h) |
| Family Room / Kitchen | Active (Nespresso) | **Reset every 7-11 h** |
| Studio | Active (2nd floor) | **Boot-loop bursts** (resets every few minutes for hours), with one stable 25 h stretch |
| 1st-floor active board | Active (shaver bridge) | Stable for 45 h |
| Play Room | Passive (confirmed `active: false`) | Stable; one reset shared with two other boards at the moment 2026.10.1 was installed |

**Findings:**
- **Not memory.** Family Room's heap settles to ~137 KB free / ~85 KB max block after boot and stays flat until each reset: no leak, no fragmentation. Studio's heap is equally flat in its stable stretch and volatile only during boot-loop bursts.
- **Not Wi-Fi** on Family Room (−40 dBm) or Studio (−45 dBm).
- **Connection churn:** Family Room makes an active connection to the coffee machine **about once a minute** (connect, ~4 s, disconnect), all day. The 1st-floor active board, connecting rarely, stays up. Working hypothesis: resets follow **active-connection activity**, not the `active: true` setting.
- **ESPHome 2026.10.x crash capture** confirms **Task wdt on core 1**. Reports marked **"Captured by a different firmware build"** appear straight after an OTA update, on stable passive boards too, with the same PC: they are the **update-time watchdog** and are ignored. Only a crash report **without** that line is evidence of the in-service fault.
- **2026.10.1** does not list a fix for the open upstream issue (#21716).

**Instrumentation added:** a `Reset Reason` debug text sensor on the three active boards (Studio, 1st floor, Family Room) (the heap and loop-time sensors were already present). Not rolled out to stable boards.

**Next:** collect the next in-service crash (decoded backtrace) and reset reasons; then run Studio **passive for 24-48 h** to test the active-connection hypothesis; report results upstream.

## Update: 2026.10.1 confirmed failing; fleet on 2026.10.2 (2 Nov 2026)

- **2026.10.1 does not fix it.** After an HA restart on 2 Nov, the Reset Reason sensors showed **"task watchdog"** on **Family Room** and **Studio**: genuine in-service resets (not the update-time watchdog). The 1st-floor board's reset was a legitimate OTA reboot.
- **Connection churn seen again:** the 1st-floor board's shaver connection was flapping on and off about **every minute**, the same pattern as Family Room's coffee machine. It supports the active-connection hypothesis; the shaver is to be re-paired.
- **2026.10.2** (released 2 Nov) includes a Bluetooth-proxy fix that **releases held connections when a new client replaces the subscriber** (esphome #22077), which is in the same area. It lists **no fix for #21716**. The whole fleet was updated, with **no YAML changes**, to isolate the effect of the release.
- **Wi-Fi signal now visible from the router** for every board (the mesh access points became router-managed nodes the same day), so signal can be checked against each reset.

**Next:** compare Reset Reasons after the 2026.10.2 OTA reboots (ignore those) over several days; hold the Studio passive test until then (one change at a time).

## Update: the cause of the in-service resets (19-22 Nov 2026)

**Instrumentation (19 Nov 13:26):** a restart counter per scanner board in HA (an `input_number` per board, incremented by an automation when its uptime falls, plus a logbook line), alongside the Reset Reason sensors.

**The pattern:** every in-service reset was a **task watchdog**, and every one happened at a **whole multiple of 10 minutes of uptime**. The only thing on these boards on a 10-minute clock is the discovery logger's interval ([doc 02](02-scanner-v2.md)): it walks the map of up to 200 devices, builds one JSON string (~8 KB) and publishes it over MQTT. Heap was healthy before each reset (no leak), so the build and publish were blocking for longer than the watchdog allows.

**What it wasn't:** message size alone. The Play Room board publishes a full 200-device list and almost never resets; the boards that reset most also had busy radios (active connections, weaker Wi-Fi), so the publish tips an already loaded board over.

**The test (one board, one change):** Family Room / Kitchen flashed 20 Nov ~22:50 with the list publish removed (the count is still published every 10 minutes). **Result: 33.6 h with no restart** (it had restarted 12 times since 19 Nov 13:26).

**Rollout (22 Nov 09:02-09:21):** the other seven scanner boards, same single change, each built from its live YAML and validated. Restart counters at 09:17, i.e. over ~68 h before the change: 1st-floor connection board 22, Family Room 12, Master Bedroom 10, two other bedrooms/office 9 and 9, Lounge 8, Studio 3, Play Room 1. Check at 24-48 h.

**Still open:**
- The **1st-floor board** has a second likely cause on top: the weakest signal in the fleet (−75 dBm), the shaver bridge component and MQTT discovery still on. One change at a time, after the rollout check.
- HA's "BLE Device List" sensors stop updating. If the list is wanted back, it returns as **small per-device messages** (one short publish per new device) rather than one large one.
- The earlier **boot-time** resets on 2026.10.0 (1-4 minutes after boot) were a different pattern and are not re-opened here.

## Update: after the rollout, and the 1st-floor board's second cause (22-26 Nov 2026)

**Rollout result:** six of the seven reflashed boards ran clean past 24 h; Family Room / Kitchen past 58 h. The office board restarted once (~11:10, 22 Nov) and has not repeated. The **1st-floor connection board** (which also runs the shaver bridge) kept resetting: 13 task-watchdog resets after its 22 Nov flash, at **irregular** uptimes (9-249 min), so no longer the 10-minute clock. Its shaver pairing had also been lost.

**Test 1: ESP-IDF 5.5.5 pin (23 Nov ~09:18).** The shaver bridge component has a known issue (its #26): ESPHome's ESP-IDF 5.5.6 drops BLE bonds. One change: the framework pinned to 5.5.5, bridge kept. 8.4 h clean, then six more resets overnight (last 04:26, 24 Nov). **The pin alone did not fix it** (kept, as the bridge's maintainer recommends).

**What did:** on 24 Nov ~09:30 the shaver was reset and **re-bonded to the bridge** (encrypted, "Paired: Yes"), and the stale HA device for the board's old name deleted. Since 04:26 that morning: **no restart for 52 h+** (to 26 Nov 08:35), against counter 36 → 42 in the 24 h before. The planned 24 h test with the bridge removed was not needed. Reading of the evidence: an unbonded bridge retrying a connection to a device that refuses it keeps the radio busy, the same active-connection load seen with the coffee machine on Family Room; with the bond back the retries stopped.

**Not closed yet:**
- The shaver **integration** isn't set up: "Read capabilities" returned only the Control service (Device Information, Battery, Platform and History failed). Next: the integration's debug log during a read, then set-up, then a fresh 24 h restart check, because its polling adds load.
- The integration still looks for the board's **old service names** (the pre-rename board name) every minute: set it up again against the renamed device.

**Other boards:** short "connection reset by peer" drops seen fleet-wide at the same moments as the plant board's (23 Nov), with no reboots and no Wi-Fi events in the router log: a network-side stall, tracked in the plant monitoring repo (doc 19), not this incident.

**ESPHome 2026.11.1** (offered 25 Nov): patch notes checked (display, modem, image, ESP8266 OTA, voice, http_request, esp32_hosted, libsodium) with nothing for these boards. **Held** until the open tests finish (one variable at a time).

## Update: the integration, the fleet update, and closure (27-28 Nov 2026)
- **Shaver integration:** found already set up and working (integration v0.34.0; a "Philips Shaver" device with 43 entities and a "Connection" device for the bridge): battery, remaining shaves and last shave duration all reporting. The board had run clean with it polling: **last boot still 24 Nov 04:26** at 27 Nov 09:40 (77 h+), heap 121 KB free, loop 19 ms, Wi-Fi −59 dBm.
- **Fleet update (27 Nov ~10:35):** every board to ESPHome 2026.11.1. On this board the ESP-IDF 5.5.5 pin stayed, and the bridge moved **1.14.3 → 1.15.0** with the component pinned to the integration's release tag (v0.34.0) instead of `main`. 1.15.0 only adds a service for GATT captures in bug reports. The **bond survived the update**: shaver connected again within minutes (confirmed 11:11).
- **24 h restart check on the new build: passed.** Every board ran 24 h+ on 2026.11.1 with no unplanned restart (28 Nov ~10:35); the 1st-floor board then ran a further **23.2 h** without a restart until a planned clean-up flash (28 Nov 19:53 → 29 Nov 19:03: uptime 83,341 s; brief "unavailable" moments at 18:20-18:51 were a router and access-point restart, the uptime didn't reset).

## Closure (29 Nov 2026)
**Incident closed.** Cause 1: the 10-minute ~8 KB device-list publish (removed 20-22 Nov). Cause 2 (1st-floor board): a lost shaver bond keeping the radio busy with refused connections (re-bonded 24 Nov), with ESP-IDF 5.5.5 pinned per the bridge's issue #26.

**Clean-up:** the HA restart-counter package (from 19 Nov) removed. Final counts, for the record: 1st floor 44, Family/Kitchen 14, office 12, master bedroom 11, Bedroom 3 11, Lounge 9, 2nd floor 6, Play room 5, almost all before the fixes. The 1st-floor board's heap and loop-time sensors removed (29 Nov build), and its MQTT discovery turned off: its sensors had been announced twice (MQTT and API), and the stale MQTT copies were cleared from the broker.

**Device-list decision:** the 10-minute list stays off; the count is published (the dependable output, [doc 02](02-scanner-v2.md)).

## Lessons
- **Line resets up against the board's own clocks.** "Whole multiples of 10 minutes of uptime" pointed straight at the one 10-minute job; wall-clock times alone hid it.
- **Big work in an interval lambda runs on the main loop.** Building and sending an 8 KB message every 10 minutes was enough to starve the watchdog on a busy board. Keep periodic work small, or spread it out.
- **Instrument before guessing.** Adding heap and loop-time sensors ruled out three hypotheses within an hour.
- **One variable per flash.** Each test changed exactly one thing.
- **Read the backtrace for *where*, not just *that*.** An idle-task backtrace on the crashed core points away from the application loop.
- **Pin external components to a release** that matches the integration ("always flash a matching pair"); `main` changes on every build.
- **A device that has lost its bond can load the board that keeps calling it.** Re-pair before rewriting the board.
- **Check upstream early.** Matching a signature to open issues stops you redesigning a working configuration to chase a platform bug.
