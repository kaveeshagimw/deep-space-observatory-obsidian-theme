---
entry: "024"
sector: "03"
date: 2026-12-23
target: NGC 7000
instrument: 1420 MHz receiver
tags:
  - observation
  - hydrogen-line
---

Long exposure on the North America Nebula, timed to the window after astronomical twilight. Seeing was steady. The [[Sky Survey Index|survey index]] holds the earlier plates, and the [catalogue entry](https://example.org) has the published coordinates. An [[Unresolved Target]] is still waiting for a note.

## Session summary

Text can be **bold**, *italic*, ==highlighted==, ~~struck through~~, or `inline code`. #deep-field #calibration

> Every photon that reached the detector tonight left its source before there was anyone here to catch it.

### Readings

| Target    | RA          | Dec         | Integration | SNR  |
| --------- | ----------- | ----------- | ----------- | ---- |
| NGC 7000  | 20h 59m 17s | +44° 31′ 44″ | 120 s       | 42.0 |
| M31       | 00h 42m 44s | +41° 16′ 09″ | 300 s       | 61.4 |
| M16       | 18h 18m 48s | −13° 49′ 00″ | 180 s       | 18.7 |
| SN2022DS  | 12h 41m 08s | +11° 52′ 43″ | 600 s       | 9.3  |

#### Checklist

- [x] Cool the low-noise amplifier
- [x] Slew to position
- [/] Integrate on target
- [ ] Drift scan for calibration
- [-] Cancelled: second pass on M16
- [!] Re-check the elevation limit switch

1. Point
2. Track
3. Integrate

##### Instrument notes

###### Footnote level

Callouts:

> [!log] Entry 024
> Dome open at 21:04 UTC. Wind 3.4 m/s, gusts 6.1 m/s, humidity 41%.

> [!observation]
> Faint arc of emission east of the target, consistent with the earlier plate.

> [!target] Next target
> M27, the Dumbbell Nebula. Rises above 20° at 22:40.

> [!telemetry]
> Drive RMS 12″, peak 20″. Connection stable.

> [!signal]
> Narrow line at 1420.41 MHz, Doppler-shifted by about −42 km/s.

> [!anomaly]
> A transient brightening in frame 118, gone by frame 119.

> [!warning]
> Front-end temperature rising: 4.82 °C.

> [!tip]
> Park the telescope before closing the dome.

```python
def snr(signal: float, noise: float) -> float:
    """Signal-to-noise ratio of an integration."""
    return signal / noise  # 42.0 for NGC 7000

targets = {"NGC 7000": 120, "M31": 300}
```

---

A footnote on the timing.[^1]

[^1]: All times in UTC.
