# WHOOP 5.0 hardware explorer

**For educational purposes only.** I own the WHOOP 5.0 strap and Wireless PowerPack studied here. I built this independent project to learn how a wearable turns light and motion into sensor readings and Bluetooth events. WHOOP, Inc. has not sponsored or endorsed this work.

[Open the interactive explorer](https://www.stablevegeta.com/projects/whoop/index.html) · [Review the evidence and sources](web/FACT_CHECK_REPORT.md)

Try **Schematic → Action & Physics Simulator → Double-Tap Strap**. Watch the two acceleration peaks, then follow the signal from the motion sensor to the processor. The browser demo uses simulated signals. It needs no device, account, Bluetooth permission or local API.

## Legal boundaries and responsible use

**Owning hardware does not grant unrestricted rights to its firmware, data or connected services.** This project grants no permission to access anyone else's device, intercept their communications, evade a subscription, bypass access controls or distribute proprietary software.

- **Contract.** [WHOOP’s U.S. Terms of Use](https://www.whoop.com/us/en/whoop-terms-of-use/) restrict device use outside the Services and reverse engineering of the Services, including software, subject to limits imposed by applicable law. These restrictions may affect even personal experiments. Check the terms that apply to your device and membership before experimenting with hardware.
- **U.S. copyright law.** [17 U.S.C. § 1201](https://www.law.cornell.edu/uscode/text/17/1201) regulates circumvention of effective access controls and distribution of certain tools. Its interoperability provision in § 1201(f) has narrow conditions, including lawful access to a copy of a program and a specific need for interoperability with independently created software. Sharing information or tools has additional limits. This project makes no claim that those conditions are met.
- **Educational use.** The [U.S. Copyright Office’s fair use guidance](https://www.copyright.gov/fair-use/) explains why educational purpose is only one consideration. Fair use depends on the facts and does not resolve contract or access-control questions.
- **Privacy and safety.** Only work with your own authorized hardware and data. Obtain consent from anyone whose data may be involved. Keep identifiers, telemetry and captures private. Do not use the model or decoded readings for medical decisions.

This summary is general U.S. information. Laws vary by jurisdiction. If your rights are unclear, use the simulator and consult a qualified lawyer before live testing or redistribution.

## Run the explorer locally

With Python 3 installed, run the following from the repository root.

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory web
```

Open [localhost on port 8765](http://127.0.0.1:8765/). The viewer loads Three.js from jsDelivr and fonts from Google Fonts. To host the demo, copy the contents of `web/` together and link to `index.html`.

## Evidence and attribution

The model combines public FCC filings, teardown information, component datasheets, [NOOP protocol research](https://github.com/ryanbr/noop) (Copyright 2026 NoopApp) and observations from my hardware. See the [source notes](web/FACT_CHECK_REPORT.md) for evidence by component. Trace routing, timing and placement are illustrative. Firmware behavior can differ between versions.

Private captures, device identifiers, telemetry databases, local configuration and third-party reference documents are excluded. The WHOOP name and product marks belong to their respective owners.
