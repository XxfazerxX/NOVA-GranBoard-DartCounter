# NOVA-GranBoard-DartCounter
GranBoard Bluetooth integration for DartCounter with LED control
# 🎯 NOVA GranBoard – DartCounter

**Connect your GranBoard directly to DartCounter via Bluetooth!**

NOVA GranBoard is a Tampermonkey userscript that allows you to use your electronic GranBoard dartboard with the DartCounter web application.

Play darts with automatic score detection, Bluetooth connectivity and automatic player switching without manually entering your scores.

## ✨ Features

- Bluetooth Low Energy (BLE) connection
- Automatic dart detection
- Automatic score submission
- Single, Double and Triple support
- Single Bull and Double Bull support
- Automatic player switching after three darts
- GranBoard Next Player button support
- Integrated NOVA control panel
- RAW Bluetooth data monitoring
- LED settings and customization (under testing)
- Google Chrome support
- Microsoft Edge support

## 🎯 Compatibility

| Device / Software | Status |
|---|---|
| GranBoard 132 | ✅ Tested |
| GranBoard 3 / 3s | ❔ Not tested |
| GranBoard Dash | ❔ Not tested |
| Google Chrome | ✅ Tested |
| Microsoft Edge | ✅ Tested |
| DartCounter Web | ✅ Tested |
| DartCounter Online Matches | 🧪 Pending testing |
| LED Control | 🧪 Under testing |

## 📦 Requirements

- A compatible GranBoard
- A computer with Bluetooth Low Energy support
- Google Chrome or Microsoft Edge
- Tampermonkey browser extension
- DartCounter account

## 🚀 Installation

### Step 1 – Install Tampermonkey

Download and install Tampermonkey:

https://www.tampermonkey.net/

Enable userscript execution in your browser extension settings if required.

### Step 2 – Install NOVA GranBoard

1. Open the userscript file in this GitHub repository.
2. Click the **Raw** button.
3. Confirm the installation in Tampermonkey.
4. Open DartCounter.

### Step 3 – Connect your GranBoard

1. Turn on your GranBoard.
2. Open https://app.dartcounter.net/
3. Open the NOVA control panel.
4. Click **Connect**.
5. Select your GranBoard from the Bluetooth device list.
6. Start a DartCounter match.
7. Select the individual dart input mode.
8. Start playing!

Your dart hits will automatically be transferred to DartCounter.

## ⚠️ Important: Browser Translation

**Disable automatic website translation!**

DartCounter must be displayed in its original English language.

Automatic translation in Google Chrome or Microsoft Edge can prevent the userscript from detecting the scoring buttons.

If Bluetooth data is received but scores are not transferred, check your browser translation settings first.

## 💡 LED Control

The NOVA control panel includes LED customization features.

LED functionality is currently being tested and may vary depending on your GranBoard model.

## 🔧 Troubleshooting

### GranBoard does not connect

- Check whether Bluetooth is enabled.
- Make sure your GranBoard is switched on.
- Disconnect the GranBoard from other applications.
- Reload DartCounter.
- Check your Tampermonkey permissions.

### Dart hits are detected but scores are not transferred

- Disable automatic browser translation.
- Make sure DartCounter is displayed in English.
- Check that a match is running.
- Select the individual dart input mode.
- Check the NOVA RAW data logs.

## 📋 Development Status

This project is currently in beta development.

- [x] Bluetooth connection
- [x] RAW data detection
- [x] Automatic scoring
- [x] Single, Double and Triple
- [x] Single Bull and Double Bull
- [x] Next Player button
- [x] Automatic player switching
- [x] Google Chrome compatibility
- [x] Microsoft Edge compatibility
- [ ] Miss detection verification
- [ ] Duplicate player switching protection verification
- [ ] Full LED functionality verification
- [ ] Online match compatibility verification
- [ ] Language-independent button detection

## 🐛 Bug Reports & Suggestions

Found a bug or have an idea for a new feature?

Please open an issue in this GitHub repository.

When reporting a bug, please include:

- GranBoard model
- Browser and browser version
- Userscript version
- Description of the problem
- RAW Bluetooth logs
- Browser console errors, if available

## 🤝 Credits

This project is based on the original GranBoard-with-Autodarts project by Lennart-Jerome.

Original project:

https://github.com/Lennart-Jerome/GranBoard-with-Autodarts

Adapted for DartCounter and further developed by NOVA.

## 📄 License

License information is pending verification of the original project's licensing terms.

## ⚖️ Disclaimer

This is an unofficial community project.

NOVA GranBoard is not affiliated with, endorsed by or officially supported by GranBoard, DartCounter, GRAN DARTS or Target Darts.

Use this software at your own risk.

---

**N Ø V Λ**

*Connecting GranBoard and DartCounter.*

Made for the darts community. 🎯

⭐ If you like this project, consider giving it a star on GitHub!
