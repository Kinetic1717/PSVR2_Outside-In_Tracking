# PSVR2_Outside-In_Tracking
# PSVR2-OutsideIn
### Open-source research project for outside-in controller tracking on PlayStation VR2 (PC)

---

## Why This Exists

PSVR2 on PC is broken. Sony's official PC adapter launched with poor tracking implementation and has seen little improvement. The community deals with:

- Constant headset drift
- Controllers freezing and flinging to positions 3+ feet away
- Tracking loss during fast or wide arm movements
- Issues present across **all games** including SteamVR home itself

This is not a hardware defect — PSVR2 tracks perfectly on PS5. This is Sony's PC driver being an incomplete, neglected side project. The community needs a fix Sony isn't going to provide.

The goal of this project is to achieve **outside-in controller tracking** for PSVR2 on PC using external IR cameras — giving us the stable, reliable tracking that Sony refuses to deliver.

---

## The Concept

PSVR2 controllers use **IR constellation tracking** — a pattern of IR LEDs that cameras read to determine position and rotation. This is the same fundamental approach used by:

- Oculus Rift CV1 (external cameras, fully documented)
- Meta Quest (constellation maps reverse engineered by community)

Quest constellation tracking tools and methodology already exist. The PSVR2 controller LED pattern just hasn't been mapped yet. This project aims to change that.

---

## Research Findings So Far

**What we know:**
- PSVR2 controller IR LEDs are visible to external cameras (confirmed via PS4 camera v2)
- In standard camera mode LEDs fade significantly beyond ~1 foot
- In dedicated IR mode (PS4 camera v2 via a driver trick) IR LEDs become fully visible — Quest controller IR sensors confirmed clearly visible in this mode
- Partial tracking has been achieved using a PSVR1 camera, though with drift
- Driver4VR and OpenVR-SpaceCalibrator are viable bridging tools once tracking data exists

**Key technical requirements identified (via Driver4VR community):**
- Dedicated IR cameras required — standard webcams insufficient
- PSVR2 controller constellation map needs to be reverse engineered
- Quest constellation tracking can serve as a framework/starting point
- End implementation would bridge into SteamVR similarly to Rift CV1 external tracking

**Current blockers:**
- PSVR2 controller IR LED positions not publicly documented
- No existing software profile for PSVR2 constellation pattern
- Needs IR camera testing at range to confirm LED visibility and pattern clarity

---

## Hardware Being Tested

- PS4 Camera v2 (in IR mode via PS3 driver method)
- PSVR1 Camera
- PSVR2 with official PC adapter
- Driver4VR (bridging tool)

---

## How You Can Help

This project is in early research stages. Contributions needed:

- **IR camera testing** — document PSVR2 controller LED visibility at various distances and angles
- **Constellation mapping** — photograph and map IR LED positions on both controllers
- **Software development** — adapt existing Quest constellation tracking tools for PSVR2 pattern
- **Documentation** — anything you find, test, or discover, write it down and share it here

---

## Goals

- [ ] Fully document PSVR2 controller IR LED constellation pattern
- [ ] Confirm viable IR camera options (PS4 camera v2 as low cost entry point)
- [ ] Adapt existing constellation tracking software for PSVR2 pattern
- [ ] Bridge tracking data into SteamVR via Driver4VR / OpenVR-SpaceCalibrator
- [ ] Provide stable outside-in controller tracking for the PSVR2 PC community

---

## Related Tools & Projects

- [Driver4VR](https://www.driver4vr.com/)
- [OpenVR-SpaceCalibrator](https://github.com/pushrax/OpenVR-SpaceCalibrator)
- [PSMoveService](https://github.com/psmoveservice/PSMoveService)
- [OpenPSVR](https://github.com/OpenPSVR)

---

## Contributing

Open an issue, start a discussion, or submit a PR. All findings welcome no matter how small — this is uncharted territory and every data point matters.

If you're a PSVR2 PC user suffering from the same tracking issues, spread the word. The more people working on this the faster it gets solved.

---

*Sony won't fix it. So we will.*
