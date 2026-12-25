# Mac mini (M4 Pro) + Dell S2721QS: kernel panic on display sleep

## Setup

| | |
|---|---|
| Mac | Mac mini, Mac16,11, M4 Pro (12-core CPU, 16-core GPU), 24 GB |
| macOS | 26.5.2 (25F84), Darwin 25.5.0 |
| Firmware | 18000.121.3 |
| Monitor | Dell S2721QS, UI at 3008 x 1692 @ 60 Hz |
| Connection | HDMI cable (Mac mini HDMI port to the Dell). No USB-C cable yet |

## The panic

```
"AppleT8122DPTXPort(lpdptx-phy0)::deactivateTimeoutOccurred(0x1000003d8): deactivate() incomplete 10 seconds after displayRelease()! (check DCPEXT)\n" @AppleT8112DPTXPort.cpp:552
```

Fuller excerpt: [panic-excerpt.txt](panic-excerpt.txt)

## Timeline (UTC+7)

| Time | Event |
|---|---|
| 2026-12-24 16:49:37 | Display turned off |
| 2026-12-24 16:49:42 | Idle sleep started |
| 2026-12-24 16:49:53 | Kernel panic |
| 2026-12-24 16:50:17 | Mac booted again |
| 2026-12-25 08:32 | Woken by mouse click, panic report saved |

Sources: the panic report, `pmset -g log`, `sysctl kern.boottime`, `last reboot`.

## Analysis

This is an interpretation of the logs, not a confirmed diagnosis.

- The display driver did not finish shutting down a DisplayPort link within 10 seconds, and macOS panicked.
- It happened as the display was turned off and the Mac went to sleep.
- The backtrace lists Apple drivers only, including `AppleDisplayCrossbar`. `roots installed: 0`.
- Compressor and swap were reported as OK.
- The monitor is connected over HDMI. A Mac mini has no built-in screen, so `lpdptx-phy0` is probably the path to that HDMI port (inference).
- Likely a driver or firmware bug, possibly triggered by the monitor or cable. A hardware fault is not ruled out.

First known occurrence. Only one panic report was found on the machine.

## If it happens again

1. Record what the screen was doing at the time.
2. Install pending macOS updates.
3. Replace HDMI with a USB-C to DisplayPort cable, from a Thunderbolt port on the Mac to the Dell's DisplayPort input.
4. As a stopgap, turn off automatic sleep in System Settings > Energy. Display-off may still trigger it.
5. If it happens with nothing external connected, run Apple Diagnostics and contact Apple.
