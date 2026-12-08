---
"tray-icon": minor
---

Add `TrayIconEvent::Click::activation_token`. With the KSNI backend it carries the XDG activation token the StatusNotifier host provided for the click, which an application needs on Wayland to raise its window in response. It is always `None` on other platforms and backends. Update `ksni` to 0.3.8.
