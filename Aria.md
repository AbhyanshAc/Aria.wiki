# ARIA User Guide

ARIA connects an AI assistant to Arduino-compatible devices over USB serial.
You can ask the assistant questions, read sensor values, run device actions,
receive device events, and trigger trusted Android automations through
MacroDroid.

This page is written for users who want to use ARIA, build a simple device,
or create a device profile. It does not require knowledge of the internal
source code.

## What ARIA does

ARIA has four parts:

1. **The ARIA app** connects to the device, stores profiles, talks to an AI
   provider, and displays results.
2. **The Arduino library** gives a sketch a small set of functions for
   registering actions, variables, and events.
3. **Your sketch** contains the real hardware behavior: motors, lights,
   sensors, relays, and safety checks.
4. **A device profile** (`aria.json` or `aria.yaml`) explains those capabilities
   to the app and the AI.

The profile does not create hardware behavior. The firmware and the profile
must use matching IDs.

## First-time setup

### Install the app

Install the Android build on an Android phone or tablet with USB host support.
Connect the Arduino with a USB OTG adapter or a compatible USB cable. Close
Arduino IDE's Serial Monitor before connecting; two applications cannot own the
same serial port at the same time.

Expo Go cannot access the Android USB host API. Use an ARIA Android development
or release build for hardware testing.

### Configure an AI provider

Open **Settings** and choose a provider. ARIA supports:

- OpenAI
- Google Gemini
- Anthropic Claude
- Groq
- OpenRouter
- Cloudflare AI
- Ollama
- OpenAI-compatible local servers (such as LM Studio)
- On-device provider, when supported by the installed build

Enter the provider's API key, model, and base URL when the provider requires
them. For local providers, the phone must be able to reach the computer's
server; `127.0.0.1` on the phone means the phone itself, not your computer.

Keep API keys private. They are stored in ARIA's secure settings storage where
the platform supports it.

### Allow microphone access

Voice features need microphone permission. Grant it when Android asks. You can
use typed messages if you do not want to enable voice input.

## Using the main screen

1. Connect a compatible device with the USB button.
2. ARIA performs a handshake and discovery.
3. The app loads the saved profile, or creates a starting profile from the
   device's discovered IDs.
4. Ask a question or give an instruction in plain language.

Examples:

- “What is the current temperature?”
- “Turn the pump on for five seconds.”
- “Set the target temperature to 24.”
- “What happened when the obstacle event was received?”

AI instructions are suggestions to the model. Firmware must still validate
values and enforce physical safety limits.

## Device profiles

Open **Manage Profile** to create, edit, import, export, or discover a profile.
Profiles can be saved as JSON or YAML. Keep a copy with the firmware project so
the profile can be restored if the phone is replaced.

### Minimal profile

```json
{
  "schemaVersion": 2,
  "device": {
    "id": "room-monitor",
    "name": "Room Monitor",
    "protocolVersion": 2,
    "baudRate": 115200
  },
  "actions": [],
  "variables": [
    {
      "id": "temperatureC",
      "name": "Temperature",
      "type": "float",
      "access": "readOnly",
      "unit": "°C"
    }
  ],
  "events": []
}
```

### Profile sections

| Section | Purpose |
| --- | --- |
| `schemaVersion` | Profile format version. New profiles use `2`. |
| `device` | Device ID, name, protocol version, and baud rate. |
| `actions` | Operations the device can perform. |
| `variables` | Values the device reports or accepts. |
| `events` | Notifications emitted by the device. |
| `integrations` | Optional Android integrations such as MacroDroid. |
| `runtime` | Optional runtime capability descriptions. |

### IDs

IDs connect the profile to firmware and AI calls. Use stable IDs such as
`temperatureC`, `lights_on`, or `pump_start`. IDs must begin with a letter and
may contain letters, numbers, underscores, dots, and hyphens.

### Actions

An action describes something the device can do:

```json
{
  "id": "set_brightness",
  "name": "Set brightness",
  "description": "Set the lamp brightness from 0 to 255.",
  "params": [
    { "id": "level", "type": "int", "min": 0, "max": 255 }
  ],
  "returns": { "type": "bool", "description": "Whether the command was accepted." }
}
```

Use descriptions, aliases, units, examples, and instructions to help the AI
choose the action correctly. Do not describe an action that the firmware does
not implement.

### Variables

Variables represent readings or settings. Supported types are `bool`, `int`,
`float`, `string`, `json`, and `raw64`.

- `readOnly` is appropriate for sensor readings.
- `writeOnly` is appropriate for values that can be sent to the device.
- `readWrite` allows both reading and changing the value.
- If `access` is omitted, ARIA treats the variable as read-only for AI use.

`min`, `max`, `precision`, `unit`, and `instructions` explain the value to the
AI. Firmware must enforce its own limits as well.

### Events

Events notify the app when something happens, for example `obstacleDetected`,
`doorOpened`, or `alarmTriggered`. The firmware must register and emit the
same event ID.

### Auto-discovery

**Auto Discover Device** reads the actions, variables, and events registered by
compatible firmware. It creates a useful starting profile, but you should add
human-readable names, descriptions, units, ranges, and safety instructions.

## Arduino setup

### Install the library

Copy the `ARIA-library` folder into your Arduino libraries directory:

- Linux: `~/Arduino/libraries/Aria`
- Windows: `Documents\\Arduino\\libraries\\Aria`
- macOS: `~/Documents/Arduino/libraries/Aria`

Open an example sketch, select the board and serial port, and upload it.

### Small working sketch

```cpp
#include <Arduino.h>
#include "Aria.h"

float temperatureC = 22.5f;

void setup() {
  Serial.begin(115200);
  ARIA.begin(Serial, "room-monitor");
  ARIA.device("Room Monitor", "1.0.0");
  ARIA.variable("temperatureC", &temperatureC, -40.0f, 80.0f);
}

void loop() {
  ARIA.loop();
  // Read the real sensor, update temperatureC, then send it:
  // ARIA.sync("temperatureC");
}
```

The `device.id`, variable ID, and baud rate must match the profile.

### Registering actions

```cpp
void turnOn(const char *arguments) {
  digitalWrite(LED_BUILTIN, HIGH);
  ARIA.result("turn_on", true);
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_BUILTIN, OUTPUT);
  ARIA.begin(Serial, "lamp");
  ARIA.registerAction("turn_on", turnOn);
}
```

For an action with no arguments, register a no-argument handler. Always perform
hardware validation in the handler; the profile's ranges do not replace it.

### Variables and events

```cpp
int brightness = 100;
bool alarm = false;

ARIA.variable("brightness", &brightness, 0, 255);
ARIA.variable("alarm", &alarm);
ARIA.event("alarm_triggered");

// Later:
ARIA.sync("brightness");
ARIA.raiseEvent("alarm_triggered", "front door");
```

Call `ARIA.loop()` frequently. It reads incoming commands and dispatches them.

### Arduino Uno memory profile

The default Uno profile is deliberately small:

- 3 actions
- 5 variables
- 3 events
- 320-byte incoming frame buffer
- 256 base64 characters maximum for raw64 data
- 128 base64 characters per raw64 chunk

Larger boards can override the limits before including `Aria.h`. Raw64 data is
base64 text, so the maximum decoded binary payload is smaller than 256 bytes.

## USB connection and discovery

1. Upload the sketch.
2. Close Serial Monitor.
3. Connect the board to the Android device through USB OTG.
4. Tap connect in ARIA.
5. Approve Android's USB permission dialog if it appears.
6. Wait for handshake and discovery.

The app and firmware must use the same protocol version and baud rate. The
current protocol version is `2`, and the normal baud rate is `115200`.

## MacroDroid integration

MacroDroid integration is Android-only. It lets ARIA trigger trusted Android
automations alongside hardware actions.

### Create a MacroDroid action

1. Install MacroDroid.
2. Create a macro.
3. Add an **HTTP Server** trigger.
4. Choose a port, normally `8022`, and a path such as `/trigger/lights_on`.
5. In ARIA, open **Plugins → Add action**.
6. Enter a stable ID, display name, description, and the full URL:
   `http://127.0.0.1:8022/trigger/lights_on`
7. Save the action and test it from the Plugins page or through a voice command.

Only add macros you created or fully trust. A MacroDroid macro can control
apps, settings, and device functions.

### Limit a profile to selected actions

```json
{
  "integrations": {
    "android": {
      "macrodroid": {
        "actions": ["lights_on"]
      }
    }
  }
}
```

The profile reference selects registered presets; it does not create the
MacroDroid macro or HTTP trigger.

## Voice, AI, and local models

Voice input requires microphone permission. The assistant can also be used by
typing. Wake-word and always-listening behavior can be changed in Settings.

For Ollama or another local server, make sure the server listens on an address
reachable from the phone and that the phone and computer are on the same
network. A local model can interpret device data, but the firmware still makes
the final hardware decisions.

## Ads, consent, and analytics

In regions where consent is required, ARIA shows Google's UMP consent flow
before requesting ads. AdMob decides whether an ad request is personalized or
non-personalized based on the consent result.

Firebase Analytics is kept disabled until the consent state allows tracking.
If the user declines analytics consent, Firebase tracking remains disabled.
The app logs the current Firebase tracking state and changes to Logcat for
diagnostics. AdMob's own SDK messages are separate.

For testing, always verify the consent form and the resulting Logcat state on a
fresh install or after resetting the UMP consent state. Do not use test IDs or
debug consent overrides in a production release.

## Privacy and data handling

AI requests may send the text of your request, selected device metadata, and
runtime readings to the provider you configure. Review that provider's policy
before using cloud AI with sensitive data. Local providers keep inference on
your network when configured that way.

The app's privacy policy is available at
<https://abhyanshac.github.io/AbhyanshAc/>. Privacy questions can be sent to
`omsjsr@gmail.com`.

## Troubleshooting

### The board is not found

- Confirm the phone supports USB host mode.
- Use a data-capable USB OTG adapter and cable.
- Close Arduino Serial Monitor and other serial tools.
- Reconnect the cable and approve the Android permission dialog.
- Confirm the sketch is running and calls `ARIA.loop()`.

### Discovery succeeds but values are empty

- Check that the profile variable ID exactly matches the firmware ID.
- Confirm the sketch updates the variable.
- Call `ARIA.sync("variableId")` after changing a value.
- Check that the variable's type and access match the profile.

### An action does nothing

- Confirm the action ID matches exactly in firmware and metadata.
- Confirm the handler is registered in `setup()`.
- Check that the handler performs the hardware operation.
- Add a result or event so the app can confirm what happened.

### The serial connection repeatedly drops

- Use the same baud rate in the sketch and profile.
- Reduce unnecessary serial printing from the sketch.
- Use a shorter or better-quality USB cable.
- Power high-current hardware separately when appropriate.

### Raw64 data is rejected

The default Uno profile accepts at most 256 base64 characters. Reduce the
binary payload, use a larger board profile, or raise the compile-time limits
only when the board has enough memory.

### MacroDroid does not trigger

- Confirm MacroDroid's HTTP Server trigger is enabled.
- Check the port and path in the URL.
- Use `127.0.0.1`, not the phone's Wi-Fi address, for the local bridge.
- Confirm the action is saved in ARIA and its ID is included in the profile if
  the profile uses an integration allow-list.

### The AI gives unsafe or incorrect commands

Improve the profile descriptions, parameter ranges, and instructions, but also
add checks in firmware. Never rely on the AI or profile alone for emergency
stops, heaters, pumps, motors, or other hazardous hardware.

## Developer and desktop builds

The repository also contains a Linux/Electron build. It uses the same metadata
and protocol concepts, but Android USB host behavior and Android MacroDroid
integration are Android-specific.

For repository development, use the documented npm workspace commands in the
project README. A production Android build is an AAB for Play Console; a local
signed APK is useful for physical testing.

## Protocol reference

The low-level contract is documented in
[`docs/ARIA_protocol.md`](../docs/ARIA_protocol.md). Frames use:

```text
T:version|id|payload\n
```

The main message types are handshake (`H`), discovery (`D`), action (`A`), set
variable (`S`), variable read or update (`V`), result (`R`), event (`N`), error
(`E`), and raw64 (`B`).

## License and redistribution

ARIA is proprietary software. Repository access, firmware library use, and
redistribution are controlled by the project owner. This guide explains use of
the authorized project and does not grant permission to copy or redistribute
the software.
