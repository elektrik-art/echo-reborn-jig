# ECHO REBORN — USB Pogo Pin JIG

A simple reusable fixture designed to reach the USB service test pads of an Amazon Echo Dot (5th generation, codename `cannoli`) without soldering wires onto its PCB or removing the main housing. The fixture attaches using two existing screw locations after removing the rubber foot.

## Parts

| Qty | Part |
| ---: | --- |
| 1 | 3D-printed JIG platform ([pogo_board_v3.stl](models/pogo_board_v3.stl)) |
| 3 | P75-B1 pointed spring test probes (pogo pins) |
| 2 | 2.5 × 25 mm self-tapping screws suitable for plastic |
| 1 | Four-conductor USB data cable, with USB-A plug |
| — | Electrically insulating adhesive or UV-curable resin |
| — | Heat-shrink tubing, solder and flux |

Tools: 3D printer, soldering iron, wire cutters/strippers, ruler or caliper, and multimeter. A UV lamp is required if using UV-curable resin.

![Two self-tapping mounting screws](images/04-mounting-screws.png)

## Assembly

### 1. Print the platform

Print the v3 STL at its original scale (millimetres). Check that the three probes fit the holes without damaging the printed part. Do not force them. Print settings are not prescribed; verify fit with your printer and material.

### 2. Prepare the USB cable

Retain the USB-A plug, remove the other connector, and expose the four insulated conductors. Use a multimeter to confirm continuity from the plug contacts; wire colours are conventional, not guaranteed.

| Signal | Typical colour | Action |
| --- | --- | --- |
| GND | Black | Connect |
| D+ | Green | Connect |
| D− | White | Connect |
| VBUS (+5 V) | Red | Cut short and insulate separately; do not connect |

Keep the data pair together as far as practicable. Never connect USB VBUS to the Echo's test pads. Disconnect both the USB cable and the Echo's power adapter during assembly and mounting.

![USB cable preparation](images/01-usb-cable.png)

### 3. Solder the wires to the probes

Solder each of the three wires to the **rear end face** of its probe, opposite the pointed spring-loaded tip. Do not solder along the side of the probe barrel. Keep solder and adhesive clear of the moving plunger. Use only as much heat and solder as needed to make a sound joint. Insulate exposed conductors and prevent shorts between neighbouring probes.

![Rear end-face solder joint](images/02-pogo-solder.png)

### 4. Install and align the probes

Carefully insert all three wired probes into the JIG. Set the distance from the underside of the JIG platform to the unloaded probe tips to **12 mm**. The tips should be aligned, and each probe must move freely.

Check the mapping against the device before fixing the probes. The reference shown below is a **view of the Echo PCB contact pads**. The JIG's contact-facing and wire-side views are mirror images of one another; check the alignment in the mounted orientation rather than copying the pattern without verifying the viewpoint.

![Reference PCB contact pattern](images/03-pcb-pinout.png)

### 5. Permanently secure the probes

Before applying resin, verify the three signal paths and confirm there are no shorts between them. Fill the recessed cavity on the wiring side of the JIG with electrically insulating UV-curable resin (or suitable insulating adhesive). Keep adhesive away from the working ends and moving parts. Cure according to the resin manufacturer's instructions; use appropriate eye and skin protection.

After curing, verify continuity, isolation and free probe movement again. Add heat-shrink tubing to protect and strain-relieve the cable where appropriate.

![Assembled JIG with three probe tips and the strain-relieved USB cable](images/05-jig-assembled.png)

## Mounting

1. Disconnect power and USB. Remove the rubber foot from the Echo Dot base.
2. Position the JIG at the intended service opening with its three probes aligned to the verified pads.
3. Use the two 2.5 × 25 mm screws to secure it without forcing the probes or overtightening in the plastic. Confirm the screw length and fit on your device before installation.
4. The Echo uses its own power adapter; the JIG carries only USB data and ground. Follow the relevant device software project's documentation for any subsequent use.

![JIG secured to the Echo Dot base with the USB-A plug disconnected](images/06-jig-mounted.png)

![Close-up of the secured JIG after the Echo Dot is powered on](images/07-jig-mounted-powered.png)

## Final checks

- [ ] Correct pin mapping and orientation.
- [ ] Each probe has continuity to its intended USB signal.
- [ ] No shorts between GND, D+, D−, or VBUS.
- [ ] The unused VBUS conductor is individually insulated.
- [ ] All probes compress and return freely.
- [ ] The fixture fits securely without excessive force.

## Scope and compatibility

This community fixture is a mechanical/electrical accessory. It was designed and tested by its author on Echo Dot 5 units. Compatibility with other models, revisions and probe variants has not been established here. Firmware installation is outside the scope of this guide.

References: [echo-dot-assist: Echo Dot 5 hardware and contact orientation](https://github.com/Gamer92000/echo-dot-assist/blob/main/devices/cannoli/README.md) and [orientation clarification](https://github.com/Gamer92000/echo-dot-assist/issues/295).

The illustrations are explanatory schematics, not manufacturing drawings. Use the STL and verify physical dimensions before use.


## Author and license

Created by **elektrik-art** (ECHO REBORN), 2026.

The original JIG design and documentation are licensed under
[Creative Commons Attribution 4.0 International](LICENSE).

Third-party materials and trademarks are excluded from this license.
