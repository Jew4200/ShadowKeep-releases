<p align="center">
  <img src="docs/icon-256.png" width="128" height="128" alt="ShadowKeep icon">
</p>

# ShadowKeep

Keeps **NVIDIA Instant Replay** turned on. NVIDIA switches it off by itself when a
protected window appears, such as Claude, ChatGPT or DRM video, and leaves it off.
ShadowKeep notices, tells you which app caused it, and turns it back on.

**[⬇ Download the latest release](../../releases/latest)** · one `ShadowKeep.exe`,
no installer, nothing else to install.

> **Using 1.2.0 to 1.4.0?** Please update. Their optional "Re-enable live" setting
> restarts NVIDIA's service, which can cut off a clip while it is being saved.

---

## At a glance

| | |
|---|---|
| **What it does** | Follows NVIDIA's capture log and turns Instant Replay back on, usually within 25 seconds |
| **How** | Sends NVIDIA's own shortcut, Alt+Shift+F10. No injection, no hooking of other programs |
| **Your recordings** | Never opened, written or changed |
| **Platform** | 64-bit Windows with an NVIDIA GPU and the NVIDIA App. Tested on Windows 11 with an RTX 5080 |
| **Admin rights** | Optional. Needed to start a stopped NVIDIA service, or while an administrator window has focus |
| **Telemetry** | None. It makes no network calls |
| **Files** | A settings file and an activity log next to the exe |

---

## How it works

1. NVIDIA's log shows that capture stopped.
2. ShadowKeep waits 20 seconds and checks that nothing is being saved or recorded.
3. It sends NVIDIA's shortcut once, then confirms in the log that capture is back.
4. If replay goes off again, it retries after 30 seconds, then 2, 5 and 10 minutes.

It also restores NVIDIA's own ShadowPlay settings if another program clears them.

## Good to know

- **Pause ShadowKeep before turning Instant Replay off yourself**, or it will turn
  it back on.
- Footage from before a shutoff is lost, because NVIDIA clears its buffer.
- Instant Replay's shortcut must be NVIDIA's default, Alt+Shift+F10. The app in
  front may also see the key press.
- It relies on NVIDIA's log format, so a future NVIDIA update could break it.

### Clips that start with garbage

NVIDIA's replay buffer has a fixed size. In very detailed scenes it overwrites its
oldest footage but still saves it, so the first seconds or minutes of the clip are
corrupted and the rest is fine. ShadowKeep cannot prevent this, but it warns you
when a saved clip was over the limit.

## Using it

Double-click `ShadowKeep.exe`. It sits in the system tray (expand the hidden-icons
`^` arrow if you don't see it). Hover to see whether replay is on. Right-click for:

- **Status**: whether replay is on, and what ShadowKeep is doing.
- **Keep Instant Replay on**: untick to pause.
- **Start with Windows**: starts as administrator if ShadowKeep is running as one.
- **Restart NVIDIA manually**: a last resort. It asks first and refuses while a
  video is being written.
- **Show recent activity** and **Exit**.

The exe is not code-signed, so Windows may warn you the first time you run it.

## Verifying a download

```powershell
Get-FileHash .\ShadowKeep.exe -Algorithm SHA256
```

Compare the result with `ShadowKeep.exe.sha256` from the same release.
