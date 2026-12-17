# Bambu X2D – Quiet Vibration Calibration (No Skip)

### Restore the original quiet vibration calibration without disabling it!

This project restores the quieter vibration calibration routine used by earlier versions of Bambu Studio on the **Bambu Lab X2D**.

Unlike solutions that completely disable the vibration sweep, this modification **keeps the calibration commands active** while restoring the earlier, quieter routine.

**Successfully tested on a Bambu Lab X2D with Bambu Studio 2.9.2.65.**

## 🔊 The Problem

With newer versions of Bambu Studio, the X2D performs a noticeably louder and longer vibration calibration before printing.

During this process, the toolhead moves to the center of the build plate and performs a prolonged vibration sweep.

The difference is immediately noticeable:

- **Older Bambu Studio:** Short, relatively quiet vibration calibration.
- **Newer Bambu Studio:** Longer, significantly louder vibration calibration.

The printer otherwise operates normally.

## 🔍 Investigation

The problem was investigated by comparing the original `Machine start G-code` from two Bambu Studio versions:

| Version | Behavior |
|---|---|
| Bambu Studio 2.8.4.57 Beta | Short, quiet vibration calibration |
| Bambu Studio 2.9.2.65 | Longer, louder vibration calibration |

Testing showed that the older Bambu Studio version restored the quieter startup behavior.

A comparison of the two G-code versions revealed changes in the following section:

`mech mode sweep`

The newer version introduced additional commands, including:

`M970.3 Q1 A5 K0 L0 T15 O3 F1 U2`

Restoring the original section from Bambu Studio 2.8.4.57 Beta successfully restored the quieter vibration calibration.

## ✅ The Solution

Instead of disabling vibration compensation, replace only the `mech mode sweep` section in the newer Bambu Studio printer profile with the original section.

### Original quiet calibration G-code

```gcode
;===== mech mode sweep start =====
M1002 gcode_claim_action : 3
G90
G1 X128 Y128 F20000
G1 Z5 F1200
M400 P200
M970.3 Q1 A5 K0 O1
M974 Q1 S2 P0
M970.3 Q0 A7 K0 O1
M970.2 Q0 W73 K1 Z0.01
M974 Q0 S2 P0
M975 S1
M400
;===== mech mode sweep end =====
```

**Important:** Do not remove the remaining calibration commands. Replace only the section between the two `mech mode sweep` markers.


## Easy Installation (Recommended)

1. 1. Download [Bambu Lab X2D 0.4 nozzle - Quiet Vibration Calibration.json](./Bambu%20Lab%20X2D%200.4%20nozzle%20-%20Quiet%20Vibration%20Calibration.json).
2. Open Bambu Studio 2.9.2.65.
3. Go to File → Import → Import Configs…
4. Select the downloaded JSON file.
5. Select the imported printer preset:
   `Bambu Lab X2D 0.4 nozzle - Quiet Vibration Calibration`
6. Slice your model and start printing.

The original printer profile remains unchanged.


## 🛠️ Manual Installation

1. Open **Bambu Studio**.
2. Select your **Bambu Lab X2D** printer.
3. Open the printer preset settings.
4. Navigate to **Machine G-code → Machine start G-code**.
5. Find the section beginning with:

   `;===== mech mode sweep start =====`

6. Replace the complete section, including the start and end markers, with the original quiet calibration G-code shown above.
7. Save the modified settings as a **new custom printer preset**.
8. Slice your model and start a test print.

Keep the original Bambu Studio printer preset unchanged so you can easily restore the default behavior.



## 🧪 Tested Configuration

| Component | Configuration |
|---|---|
| Printer | Bambu Lab X2D |
| Nozzle | 0.4 mm |
| Bambu Studio | 2.9.2.65 |
| G-code source | Bambu Studio 2.8.4.57 Beta |
| Result | Quiet vibration calibration restored |
| Vibration sweep | Enabled |
| Input shaping | Enabled (`M975 S1`) |

### Test Result

After replacing the `mech mode sweep` section, the printer returned to its original short, quiet vibration calibration.

The modification was successfully tested during an actual print startup.

**No firmware downgrade or factory reset is required to apply this modification.**

## ⚠️ Important Notes

- This modification has been tested on the **Bambu Lab X2D** only.
- It restores an older calibration sequence; it has not been independently verified to provide identical compensation accuracy to the newer sequence.
- Results may differ with other printer models, firmware versions, or future Bambu Studio releases.
- Always keep a backup of the original `Machine start G-code`.
- After updating Bambu Studio, check whether the original printer profile has been changed or improved.
- Use this modification at your own discretion.

## 📌 Why Not Disable Vibration Calibration?

Some solutions remove or comment out the vibration calibration commands entirely.

This project takes a different approach.

**The goal is not to skip vibration calibration, but to restore the earlier, quieter calibration procedure.**

The original `M970.x`, `M974`, and `M975` commands remain present.

## 📄 Project Status

**Working – Tested on Bambu X2D with Bambu Studio 2.9.2.65**

Future updates may include an importable Bambu Studio printer preset and compatibility testing with newer versions.

---

**Happy printing — and enjoy the silence!** 🤠# Bambu-X2D-Quiet-Vibration-Calibration-No-Skip-
Restores the original quiet vibration calibration on Bambu Lab X2D without disabling input shaping or skipping the vibration sweep. Tested with Bambu Studio 2.9.2.65.
