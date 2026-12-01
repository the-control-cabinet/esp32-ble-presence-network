# Changelog

## [2.7.1] - 2026-12-01 (batch 22)
- README: status moved from the title to the status badge; portfolio numbering replaced by the programme steps (A-F) and levels; portfolio badge links to the account page.

## [2.7.0] - 2026-11-29
- Incident 03 **closed**: 24 h check passed on 2026.11.1 (1st-floor board 23.2 h clean to a planned flash); restart counter retired with final counts; 1st-floor board diagnostic sensors removed and MQTT discovery turned off (duplicate announcements cleared); device list stays off, count kept.
- README: status and roadmap.

## [2.6.0] - 2026-11-27
- Incident 03 update: shaver integration found set up and reporting (board clean 77 h+ with it); fleet to ESPHome 2026.11.1; bridge 1.15.0 pinned to the integration's release tag; bond survived the update; closure pending the 24 h check. New lesson (pin external components to a release).
- README: roadmap.

## [2.5.0] - 2026-11-26
- Incident 03 update (22-26 Nov): rollout result; the 1st-floor board's irregular resets; ESP-IDF 5.5.5 pin (bridge issue #26) didn't fix them alone; re-bonding the shaver did (52 h+ clean); shaver integration set-up and old service names still open; fleet-wide reset-by-peer drops are network-side; ESPHome 2026.11.1 checked and held. New lesson.
- README: incident summary, document table, roadmap.

## [2.4.0] - 2026-11-22
- Incident 03: in-service cause found: every task-watchdog reset at a whole multiple of 10 minutes of uptime, i.e. the discovery logger's ~8 KB list publish. One-board test (count only) ran 33.6 h clean; rolled out to all eight scanner boards on 22 Nov. Restart counter instrumentation; open items (1st-floor board's second cause, list as per-device messages).
- config/ble-scanner-dedup.yaml: count-only interval. config/ha-mqtt-sensors.yaml: note on the stale list sensors.
- README: incident summary and roadmap.

## [2.3.0] - 2026-11-02
- Incident 03: 2026.10.1 confirmed failing (in-service task-watchdog resets on Family Room and Studio); shaver connection churn; fleet updated to 2026.10.2 (Bluetooth-proxy held-connection fix, no fix for #21716) with no YAML changes; router-side Wi-Fi signal now available per board.

## [2.2.0] - 2026-10-31
- Incident 03: 48-hour uptime comparison, heap analysis (no leak), Nespresso connection churn, crash-capture findings (update-time watchdog vs in-service), Reset Reason sensors, next tests.

## [2.1.1] - 2026-10-28
- Fleet table: VPin cabinet board added (11 ESP32 proxies in total).

## [2.1.0] - 2026-10-27
- Calibration exercise (planned): survey, global ref_power/attenuation, per-receiver offsets, walk test, acceptance criteria, re-calibration triggers (doc 05); record-sheet templates in data/.

## [2.0.0] - 2026-10-27
- Proxy roles: one connection proxy per floor, passive proxies, lean monitoring boards (doc 01, config/proxy-profiles.yaml).
- Discovery logger v2 (std::map; work only for new devices; active scanning for names) (doc 02).
- Incident write-up: task-watchdog resets on ESPHome 2026.10.0, elimination table, upstream reports, status open (doc 03).
- Rename and clean-up runbook: HA reconfigure, Bermuda, MQTT discovery off, retained-message clearing, orphaned entities, recorder glob (doc 04).
- HA sensor and recorder examples updated.

## [1.0.0] - 2026-10-27
- Architecture, room presence (Bermuda, private BLE), on-device de-duplicating scanner (YAML), HA sensors, issues (memory crash, keepalive, JSON attributes), roadmap.
