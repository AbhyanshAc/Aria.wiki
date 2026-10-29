# ARIA: The Complete Beginner’s & User Guide

ARIA (*Autonomous Robotic & Interactive Assistant*) lets you talk to compatible Arduino microcontrollers and smart hardware using everyday natural language and AI. With ARIA, you can check what your device senses (such as temperature, soil moisture, or distance), tell it to perform physical actions (like turning lights on, moving motors, or sounding buzzers), and link it to phone automations like MacroDroid or smart-home webhooks.

This guide is designed for **everyone**—from hobbyists and students who have never touched an Arduino or an AI app before, to experienced makers who want a reference for device profiles, webhooks, and AI provider configurations.

> [!NOTE]
> This guide explains how to use the installed ARIA application and configure device profiles and webhooks. It does not contain ARIA app source code or instructions for compiling or building the Android application.

---

## Table of Contents

1. [In Simple Terms: How ARIA Works](#in-simple-terms-how-aria-works)
2. [What You Need Before Starting](#what-you-need-before-starting)
3. [First-Time Launch & Permissions](#first-time-launch--permissions)
4. [Tour of the App Interface](#tour-of-the-app-interface)
   - [Main Chat Screen & Composer](#main-chat-screen--composer)
   - [The Side Drawer](#the-side-drawer)
   - [Switching Models On the Fly](#switching-models-on-the-fly)
   - [Daily Character Budget & Ad Refills](#daily-character-budget--ad-refills)
   - [Presentation Mode (Exhibition Lock)](#presentation-mode-exhibition-lock)
5. [Setting Up an AI Provider](#setting-up-an-ai-provider)
   - [Cloudflare Workers AI](#1-cloudflare-workers-ai)
   - [OpenAI (ChatGPT)](#2-openai-chatgpt)
   - [Google Gemini](#3-google-gemini)
   - [Anthropic Claude](#4-anthropic-claude)
   - [Groq](#5-groq)
   - [OpenRouter](#6-openrouter)
   - [Ollama (Local Server on PC)](#7-ollama-local-pc-server)
   - [Local AI (On-Device ONNX / TFLite)](#8-local-ai-on-device-models)
6. [Connecting Your Hardware](#connecting-your-hardware)
   - [Connecting via USB OTG](#step-by-step-connecting-via-usb)
   - [Important: Serial Port Exclusivity](#important-close-other-serial-apps-first)
   - [Checking the Connection Status](#checking-the-connection-status)
   - [The Protocol Inspector](#the-protocol-inspector-diagnostic-tool)
7. [Device Profiles: The Hardware Menu](#device-profiles-the-hardware-menu)
   - [Why Profiles Exist](#why-profiles-exist)
   - [Profile Structure & Syntax (Schema v2)](#profile-structure--syntax-schema-v2)
   - [Actions: What the Device Can Do](#actions-what-the-device-can-do)
   - [Variables: What the Device Senses or Sets](#variables-what-the-device-senses-or-sets)
   - [Events: Spontaneous Device Alerts](#events-spontaneous-device-alerts)
   - [Integrations: Webhook & Automation Allow-lists](#integrations-webhook--automation-allow-lists)
   - [Complete Example Profiles](#complete-example-profiles)
     - [Example 1: Moisture & LED Demo Profile](#example-1-moisture--led-demo-profile)
     - [Example 2: Smart Garden / Greenhouse Profile](#example-2-smart-garden--greenhouse-profile)
     - [Example 3: Mobile Rover / Obstacle Buggy Profile](#example-3-mobile-rover--obstacle-buggy-profile)
8. [Managing Profiles in the App](#managing-profiles-in-the-app)
   - [Testing Readings & Actions (Profile View)](#testing-readings--actions-profile-view)
   - [Using the Visual Capability Builder](#using-the-visual-capability-builder)
   - [Editing Raw JSON / YAML & Formatting](#editing-raw-json--yaml--formatting)
   - [Auto Discover Device](#auto-discover-device)
   - [Saved Profile vs. Discovered Device Preference](#saved-profile-vs-discovered-device-preference)
9. [Talking to ARIA (Voice & Chat)](#talking-to-aria-voice--chat)
   - [Typing Messages](#typing-messages)
   - [Manual Push-to-Talk (Microphone Button)](#manual-push-to-talk-microphone-button)
   - [Always-On Listening & Wake Words](#always-on-listening--wake-words)
   - [Read Responses Aloud (Spoken Feedback)](#read-responses-aloud-spoken-feedback)
10. [Webhooks & MacroDroid Automations](#webhooks--macrodroid-automations)
    - [What Webhooks Do](#what-a-webhook-does)
    - [Adding a Webhook in ARIA](#adding-a-webhook-in-aria)
    - [What Data ARIA Sends to Your Webhook](#what-data-aria-sends-to-your-webhook)
    - [How Webhooks Can Return Speech and Commands](#how-webhooks-can-return-speech-and-commands)
    - [MacroDroid Integration Step-by-Step](#macrodroid-integration-step-by-step)
    - [The LED Off and On Loop Demo](#the-led-off-and-on-loop-demo)
11. [App Settings & Preferences](#app-settings--preferences)
    - [Appearance & Themes](#appearance--themes)
    - [Hardware Event Handling Policies](#hardware-event-handling-policies)
    - [Managing Saved Data & Chat History](#managing-saved-data--chat-history)
    - [Legal, Privacy, and Ad Options](#legal-privacy-and-ad-options)
12. [Comprehensive Troubleshooting Guide](#comprehensive-troubleshooting-guide)
13. [Safety, Privacy, and Cost Considerations](#safety-privacy-and-cost-considerations)

---

## In Simple Terms: How ARIA Works

Think of ARIA as a team made up of five distinct parts:

```
[ You (Voice/Text) ]
         │
         ▼
[ ARIA Android App ] ◄───► [ Device Profile (Menu of Capabilities) ]
         │                               │
         ├───► [ AI Provider (Cloud/PC) ]┘
         │
         ├───► [ USB Serial Cable ] ───► [ Arduino / Microcontroller ]
         │                                       │
         │                                       ▼
         │                         [ Physical Sensors & Motors ]
         │
         └───► [ Webhook / MacroDroid (Optional Automations) ]
```

1. **ARIA (The App):** The control center on your Android phone or tablet. It captures your speech or text, talks to the AI, communicates across the USB cable to the microcontroller, and manages automations.
2. **The Board (The Hands & Eyes):** A microcontroller (like an Arduino Uno, Mega, Nano ESP32, Raspberry Pi Pico, or ESP32) physically connected to your phone with a USB cable. It reads sensors (like temperature, distance, or light) and controls hardware (like LEDs, relays, motors, or buzzers).
3. **The Device Profile (The Menu):** A written list (stored in JSON or YAML format) that describes what the connected board can do and sense. Just like a restaurant menu tells a waiter what dishes the kitchen can prepare, the device profile tells ARIA's AI what actions and readings exist on that specific board. **The profile is only a description**—it cannot give a board capabilities the board doesn't physically have.
4. **The AI Provider (The Brain):** The artificial intelligence service (such as Gemini, OpenAI, Claude, Groq, or Ollama) that interprets your natural language, checks the device profile, and decides which action to call or how to answer your question.
5. **Webhooks & MacroDroid (The Extenders):** Optional bridges that allow ARIA to trigger automations on your phone (like showing Android notifications) or over the internet (like messaging a Discord channel, Home Assistant, or Node-RED).

---

## What You Need Before Starting

To use ARIA, gather the following:

1. **An Android Phone or Tablet with USB OTG Support:** Almost all modern Android devices support **USB Host / USB On-The-Go (OTG)**. This allows the phone to power and talk to USB peripherals.
2. **The Installed ARIA App:** Installed directly on your Android device. *(Note: Expo Go is a development runner and cannot connect to USB serial devices; use the full ARIA installation).*
3. **A Compatible Microcontroller Board:** Any microcontroller programmed with ARIA-compatible firmware (such as the ARIA Arduino Library). Common boards include Arduino Uno R3/R4, Nano, ESP32, ESP8266, STM32, or Raspberry Pi Pico.
4. **A USB Cable & OTG Adapter:**
   - A data-capable USB cable matching your board's USB port (USB-B, Mini-USB, Micro-USB, or USB-C).
   - If your phone has a USB-C port and your cable is standard USB-A, you need a small USB-C to USB-A OTG adapter.
   - *Ensure the cable is a data cable, not a charging-only cable.*
5. **A Device Profile:** A `.json` or `.yaml` profile provided with your hardware, or created directly in ARIA using the built-in profile editor or Auto-Discovery feature.
6. **An AI Provider Account or Key (Optional for basic controls, required for AI speech):** An API key from a provider like Google Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, or Cloudflare, or a local server running Ollama.

---

## First-Time Launch & Permissions

When you first open ARIA, you will be greeted by the Welcome Screen:

1. **Welcome Screen:** Tap **Continue** to agree to the Terms of Service & Privacy Policy and enter the app.
2. **Microphone Permission:** When prompted by Android, grant **Microphone Permission** if you want to speak commands using your voice. If you deny it, ARIA still works fully by typing messages in the chat box.
3. **USB Permission:** When you plug your Arduino board into the phone's USB port, Android will display a system pop-up asking:
   > *"Allow ARIA to access this USB device?"*
   Check **Always allow** (if you want the phone to remember this board) and tap **Allow** or **OK**.
4. **Network Access:** ARIA requires internet access only if you use a cloud AI provider (like OpenAI, Gemini, or Claude) or external webhooks. If you use on-device AI or an offline profile viewer, no external internet is used.

---

## Tour of the App Interface

```
┌────────────────────────────────────────────────────────┐
│  [≡] ARIA                  [14.2K left]  [+]  [ (M) ]  │ ◄── Header Bar
├────────────────────────────────────────────────────────┤
│                                                        │
│                    ( Glowing Orb )                     │
│                                                        │
│                     Good evening,                      │
│              Can I help you with anything?             │
│                                                        │
│   ┌────────────────────────┐  ┌────────────────────┐   │
│   │ Brainstorm creative... │  │ Rewrite message... │   │ ◄── Starter Prompt Cards
│   └────────────────────────┘  └────────────────────┘   │
│                                                        │
│                  [↻ Refresh prompts]                   │
│                                                        │
├────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────┐  │
│  │ How can ARIA help you today?                     │  │ ◄── Text Input
│  ├──────────────────────────────────────────────────┤  │
│  │ [cpu gpt-4o-mini ▼]                   [mic / ↑]  │  │ ◄── Model Pill & Mic
│  └──────────────────────────────────────────────────┘  │
│       Please double-check responses.                   │
└────────────────────────────────────────────────────────┘
```

### Main Chat Screen & Composer

- **Header Bar:**
  - **Menu Icon `[≡]` (Top Left):** Opens the side drawer containing USB connection controls, profile management, webhooks, and chat history.
  - **Character Budget Pill `[14.2K left]`:** Shows your remaining daily character quota for cloud AI models. If quota is exhausted, it changes to a red **Refill needed** pill. Tapping it lets you watch short rewarded ads to instantly refill your budget. If you use an exempt or local provider (like Ollama or Local AI), it displays **Unlimited**.
  - **New Chat Icon `[+]`:** Clears the active chat and begins a fresh conversation session.
  - **Avatar Icon `[(M)]` (Top Right):** Opens the **Settings** modal to configure AI providers, wake word detection, themes, and preferences.
- **Empty State & Glowing Orb:** When starting a new conversation, ARIA displays an animated glowing orb and prompt suggestion cards. Tap any prompt card to send that query immediately, or tap **Refresh prompts** to get new ideas.
- **Message List:** Displays user messages (aligned to the right in accent color) and ARIA's responses (aligned to the left in card style). Code blocks and JSON data are cleanly formatted and selectable.
- **Composer Card (Bottom):**
  - **Text Input Box:** Type questions or hardware instructions here. Press your keyboard's **Send** or tap the **Arrow-Up `↑`** button.
  - **Model Selector Pill `[cpu <model-name> ▼]`:** Located in the bottom-left of the input card. Tap it anytime to open the model selector and switch models without digging into deep settings menus.
  - **Voice / Mic Button `[mic]`:** Tap once to speak. When active, it switches to a recording state showing an **`✕` Cancel** button and a green/primary **`↑` Send** button once speech pauses.

---

### The Side Drawer

Swipe in from the left edge of your screen or tap the **Menu `[≡]`** button in the top header to open the drawer:

1. **USB Serial Board Card:**
   - **Status Badge:** Shows the real-time hardware status:
     - `Disconnected` (Grey): No device currently communicating.
     - `Connecting...` or `Scanning...` (Orange): Negotiating USB connection or baud rate.
     - `Connected` (Green): Hardware is linked and ready for commands.
     - `Error` (Red): USB connection failed or was severed.
   - **Connect / Disconnect Button:** Primary action button. Tap **Connect** to initialize the serial port, or **Disconnect** to safely close it.
   - **Profile Line:** Displays how many actions and variables are currently loaded in the active profile (e.g. `2 actions / 1 variables`).
   - **Protocol Inspector Button:** Opens the live serial terminal log viewer.
   - **Manage Profile Button:** Navigates directly to the Device Profile viewer and editor.
   - **Webhooks Button:** Opens external HTTP automation and MacroDroid integrations.
2. **Getting Started Card:** Quick links to download the official ARIA Arduino library from GitHub and open the online documentation wiki.
3. **Chat History Section:**
   - Lists your previous conversations in chronological order.
   - The currently open chat is highlighted with an **Active** badge.
   - Tap any chat title to instantly switch back to that conversation.
   - Tap the three vertical dots `⋮` beside any chat session to delete it permanently.
   - Tap the pencil/edit icon to start a new chat directly from the drawer.
4. **Footer:** Displays a reminder of the active wake phrase (`Say "Hey ARIA" to start a command`).

---

### Switching Models On the Fly

You do not need to go into Settings just to change models:

1. On the main chat screen, tap the model pill above the input box (e.g. `[cpu gpt-4o-mini ▼]`).
2. A bottom sheet slides up showing the available models for your active provider.
3. Use the search bar to filter by name.
4. Tap any model to select it. The modal closes and ARIA immediately uses that model for your next message.
5. Tap the **Refresh icon `[↻]`** in the header to force-fetch an updated catalog from the provider.

---

### Daily Character Budget & Ad Refills

To help provide access to premium cloud AI models (like OpenAI GPT-4o, Google Gemini, and Claude) without requiring upfront subscription fees, ARIA provides a daily character budget:

- **Daily Budget:** 15,000 characters per calendar day for cloud providers.
- **What Counts:** Both your message length and the AI's response text count toward the budget.
- **What Happens When Budget Runs Out:** The input box shows a locked card explaining: *"Daily budget used. AI usage: 15,000 / 15,000 chars. Watch ads to refill."*
- **Refilling in 30 Seconds:** Tap **Watch 2 ads to refill**. After watching two short rewarded advertisements, your full 15,000 character allowance is restored immediately.
- **Quota-Exempt Providers:** On-device local models, local Ollama servers, and open endpoints are exempt from this limit and always display **Unlimited**.

---

### Presentation Mode (Exhibition Lock)

If you are displaying your Arduino project at a science fair, maker faire, school demonstration, or company booth, you may want visitors to talk to ARIA without tampering with your phone settings, closing the app, or reading your chat history.

ARIA includes a built-in **Presentation Mode**:

1. **Setting a PIN:**
   - When entering Presentation Mode for the first time, ARIA asks you to set a 4-digit security PIN on a numeric keypad.
   - Confirm the PIN. It is securely saved in your device's encrypted storage.
2. **Lock Behavior:**
   - The Android system navigation bar (Home, Back, Recent Apps) and the top notification bar are automatically hidden.
   - Settings and destructive controls are hidden.
   - A discreet floating badge appears at the bottom: **`[🔒 Enter PIN to exit]`**.
3. **Unlocking:**
   - Tap the lock badge.
   - Enter your 4-digit PIN on the keypad. If correct, full access is restored and the navigation bar reappears. If incorrect, the keypad shakes with haptic feedback.

---

## Setting Up an AI Provider

Open **Settings** (tap the avatar icon in the top-right header). Under the **AI Provider** section, you will see pills for each supported provider:

```
[ Cloudflare ] [ OpenAI ] [ Gemini ] [ Claude ] [ Groq ] [ OpenRouter ] [ Ollama ] [ Local AI ]
```

Tap a provider pill to reveal its configuration fields. After filling in the details, scroll to the bottom and tap **Save settings**.

---

### 1. Cloudflare Workers AI

Cloudflare Workers AI runs models globally across Cloudflare's serverless edge network. It offers fast inference and a generous free tier.

- **Account ID:** Found on your Cloudflare dashboard (under Workers & Pages in the right sidebar).
- **API Token:** Create a token at `dash.cloudflare.com/profile/api-tokens` using the template **Workers AI (Read)**.
- **Model:** Tap one of the built-in model pills:
  - `@cf/meta/llama-3.1-8b-instruct` (Fast and capable)
  - `@cf/meta/llama-3-8b-instruct`
  - `@cf/mistral/mistral-7b-instruct-v0.1`
- **Use Custom Model (Switch):** Turn this switch ON if you want to enter another exact Cloudflare model identifier manually (e.g. `@cf/qwen/qwen1.5-14b-chat`).

---

### 2. OpenAI (ChatGPT)

Connects directly to OpenAI's models.

- **API Key:** Paste your secret API key from `platform.openai.com/api-keys` (starts with `sk-...`).
- **Model:** Enter the model name you want to use. Common examples:
  - `gpt-4o-mini` *(Recommended: fast, cost-effective, excellent tool calling)*
  - `gpt-4o` *(High capability)*
  - `gpt-3.5-turbo`
- **Base URL (Optional):** Leave this blank for official OpenAI servers. If you use an OpenAI-compatible proxy, gateway, or self-hosted server (such as vLLM, LocalAI, or LiteLLM), enter its endpoint here (e.g. `https://my-proxy.example.com/v1`).

---

### 3. Google Gemini

Connects to Google DeepMind's Gemini models.

- **API Key:** Create a free API key at **Google AI Studio** (`aistudio.google.com`).
- **Model:** Enter the desired Gemini model:
  - `gemini-1.5-flash` *(Recommended: extremely fast, large context, very economical)*
  - `gemini-1.5-pro` *(Highest intelligence)*

---

### 4. Anthropic Claude

Connects to Anthropic's Claude models.

- **API Key:** Get your key from `console.anthropic.com` (starts with `sk-ant-...`).
- **Model:** Enter the model identifier:
  - `claude-3-5-sonnet-latest` *(Exceptional reasoning and instruction following)*
  - `claude-3-5-haiku-latest` *(Rapid and lightweight)*

---

### 5. Groq

Groq uses specialized LPU (Language Processing Unit) chips that deliver virtually instantaneous responses (hundreds of tokens per second).

- **API Key:** Create a key at `console.groq.com/keys` (starts with `gsk_...`).
- **Model:** Enter a supported model name:
  - `llama-3.3-70b-versatile` *(Top recommendation on Groq)*
  - `llama-3.1-8b-instant` *(Super-fast)*
  - `mixtral-8x7b-32768`
- **Base URL (Optional):** Leave blank unless using an enterprise proxy.

---

### 6. OpenRouter

OpenRouter is an aggregator that gives you access to hundreds of AI models from different companies through a single API key.

- **API Key:** Create a key at `openrouter.ai/keys` (starts with `sk-or-...`).
- **Model:** Enter the full model string from OpenRouter, such as:
  - `meta-llama/llama-3.1-8b-instruct:free` (Free tier)
  - `anthropic/claude-3.5-sonnet`
  - `google/gemini-flash-1.5`
  - `mistralai/mistral-nemo`
- **Base URL (Optional):** Leave blank (defaults to `https://openrouter.ai/api/v1`).

---

### 7. Ollama (Local PC Server)

Ollama lets you run large language models completely offline on your own laptop or desktop computer (e.g., Llama 3, Mistral, Phi-3).

- **Base URL:** The network IP address and port of your computer running Ollama.
  > [!WARNING]
  > **Do NOT use `http://127.0.0.1:11434` or `http://localhost:11434` on your phone!**
  > The address `127.0.0.1` means *"this same device"*. On your phone, that points to the phone itself, not your computer.
  > Instead, find your computer's local Wi-Fi IP address (e.g., `192.168.1.150` on Windows by typing `ipconfig` in Command Prompt, or `ifconfig`/`ip a` on Linux/macOS) and configure Ollama to listen on all interfaces (`OLLAMA_HOST=0.0.0.0`).
  > Enter: `http://192.168.1.150:11434`
- **Model:** The name of a model you have already pulled onto your computer with `ollama pull`, such as `llama3.2`, `mistral`, or `phi3`.

---

### 8. Local AI (On-Device Models)

For complete privacy and offline operation with no external servers, ARIA supports running lightweight machine learning models directly on your phone's processor:

- **Runtime:** Choose **ONNX Runtime** (`.onnx`) or **TensorFlow Lite** (`.tflite`).
- **Model File:** Tap **Choose .onnx or .tflite model** to open your Android file picker and select a compatible quantized model file stored on your phone.
- **Important Note:** On-device neural engines execute raw math tensors. A chat model requires a matching tokenizer and input/output tensor map to convert text into numbers and back. For most beginners, using **Cloudflare**, **Gemini**, or **Ollama** is dramatically easier.

---

## Connecting Your Hardware

### Step-by-Step: Connecting via USB

1. **Power Your Board:** Plug the USB cable into your Arduino. If your phone has a USB-C port and your cable is standard USB-A, attach your USB OTG adapter to the phone end.
2. **Open the Side Drawer:** Tap the **Menu `[≡]`** button in ARIA.
3. **Tap Connect:** In the USB serial board card, tap the primary **Connect** button.
4. **Accept the Android USB Prompt:** When Android asks *"Allow ARIA to access this USB device?"*, check **Always allow** and tap **OK**.
5. **Wait for Status `Connected`:** The badge turns green and reads **Connected**. ARIA automatically queries the board and synchronizes the active profile.

---

### Important: Close Other Serial Apps First

> [!CAUTION]
> **Only one application can use a serial port at a time.**
> If your Arduino is plugged into a computer with the Arduino IDE **Serial Monitor** open, or if another serial terminal app is running on your phone, ARIA will be blocked from opening the port. Close the Serial Monitor and any other serial applications before attempting to connect in ARIA.

---

### Checking the Connection Status

| Badge Status | What It Means | Recommended Action |
| :--- | :--- | :--- |
| **Disconnected** (Grey) | The USB port is closed. | Tap **Connect**. Make sure the cable is plugged in firmly. |
| **Connecting / Scanning** (Orange) | ARIA is opening the serial channel and checking the baud rate. | Wait a few seconds for handshaking to complete. |
| **Connected** (Green) | Ready! Two-way communication is active. | You can now speak or type commands. |
| **Error** (Red) | The connection failed or was unplugged. | Unplug and replug the USB cable, ensure the OTG adapter is seated, and tap **Connect** again. |

---

### The Protocol Inspector (Diagnostic Tool)

If you want to see what is happening across the USB cable in real time, open the side drawer and tap **Protocol Inspector**. This gives you a live serial monitor:

- **DISCOVERY Tab:** Shows every raw message sent (`SEND`) and received (`RECV`) across the serial wire with millisecond timestamps. Tap **Clear** to wipe the log.
- **FIRMWARE Tab:** Displays the structured JSON metadata that the connected board reported during its discovery handshake (board name, firmware version, registered actions and variables).
- **PROFILE Tab:** Displays the final merged manifest that ARIA's AI uses when deciding what commands to run.
- **CHAT Tab:** Shows the conversation history log between user and AI.

---

## Device Profiles: The Hardware Menu

### Why Profiles Exist

An AI cannot read minds, and it cannot automatically know what is soldered to your Arduino pins. A **Device Profile** is a standardized document that tells ARIA:

- The name and identity of your device.
- What serial communication speed (baud rate) to use.
- What **Actions** the device can perform (e.g. `led_on`, `water_plant`).
- What **Variables** the device reports (e.g. `temperature`, `battery_level`).
- What **Events** the device can send when something happens (e.g. `button_pressed`, `obstacle_detected`).
- Which **Webhooks** are authorized to work with this device.

Profiles are stored in **JSON** (or YAML) format following **Schema Version 2**.

---

### Profile Structure & Syntax (Schema v2)

Here is a breakdown of every top-level field in a profile:

```json
{
  "schemaVersion": 2,
  "device": {
    "id": "my-device-id",
    "name": "Friendly Device Name",
    "protocolVersion": 2,
    "baudRate": 115200
  },
  "capabilities": {
    "voice": true,
    "events": true
  },
  "actions": [ ... ],
  "variables": [ ... ],
  "events": [ ... ],
  "integrations": {
    "webhooks": {
      "actions": [ ... ]
    }
  }
}
```

#### Field Specifications:

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| `schemaVersion` | Integer | Yes | Format version. Always use `2` for modern profiles. |
| `device.id` | String | Yes | Short alphanumeric identifier matching the board (e.g. `garden-bot`). Letters, numbers, `_`, `-`, `.` only. |
| `device.name` | String | Yes | Human-friendly name displayed on screen (e.g. `"Smart Garden Monitor"`). |
| `device.protocolVersion` | Integer | Optional | Communication protocol version (default `2`). |
| `device.baudRate` | Integer | Yes | Serial speed. **Must match `Serial.begin(...)` on your board!** Standard default is `115200`. Allowed range: `1200` to `2000000`. |
| `actions` | Array | Yes | List of physical commands the board can execute. |
| `variables` | Array | Yes | List of data values or settings the board exposes. |
| `events` | Array | Optional | List of asynchronous alerts the board can emit. |
| `integrations` | Object | Optional | List of external webhook IDs permitted to interact with this profile. |

---

### Actions: What the Device Can Do

An **Action** represents a function or routine the board can run.

```json
{
  "id": "set_led",
  "name": "Set LED Brightness",
  "description": "Adjusts the brightness of the main warning LED.",
  "params": [
    {
      "id": "brightness",
      "name": "Brightness",
      "type": "int",
      "min": 0,
      "max": 255,
      "default": 128,
      "required": true,
      "description": "PWM brightness value between 0 (off) and 255 (maximum)."
    }
  ],
  "returns": {
    "type": "bool",
    "description": "True if the hardware accepted the command."
  },
  "dangerLevel": "low"
}
```

#### Action Fields:
- **`id` (Required):** Exact identifier the board recognizes. Must start with a letter and contain only `a-z`, `A-Z`, `0-9`, `_`, `.`, or `-`.
- **`name` (Required):** Clear label shown in the UI.
- **`description` (Recommended):** Explains to the AI **when and why** to invoke this action. High-quality descriptions prevent AI mistakes!
- **`params` (Optional):** Arguments required by the action. Each parameter has:
  - `id`: Parameter name.
  - `type`: Allowed data types: `bool` (true/false), `int` (whole number), `float` (decimal), `string` (text), `json`, `raw64` (base64 binary), or `enum` (selection).
  - `values`: (When type is `enum`) list of allowed strings (e.g. `["forward", "reverse", "stop"]`).
  - `min` / `max`: Numerical range boundaries.
  - `default`: Default value if none is spoken.
  - `required`: Boolean (`true` or `false`).
- **`returns` (Optional):** Describes what the board sends back after execution (`type`, `unit`, `mime`, `description`).
- **`dangerLevel` (Optional):** `"low"`, `"medium"`, or `"high"`. High-risk actions (like heaters or high-speed motors) prompt extra confirmation.

---

### Variables: What the Device Senses or Sets

A **Variable** represents sensor data or a configuration setting.

```json
{
  "id": "roomTempC",
  "name": "Room Temperature",
  "aliases": ["temperature", "temp", "indoor heat"],
  "description": "Live temperature read from the onboard DHT22 sensor.",
  "type": "float",
  "unit": "°C",
  "precision": 1,
  "min": -40.0,
  "max": 80.0,
  "access": "readOnly",
  "instructions": [
    "Always state the temperature in Celsius unless the user specifically asks for Fahrenheit."
  ]
}
```

#### Crucial Concept: Variable `access`
The `access` field dictates how the AI is allowed to interact with the variable:
- **`"readOnly"` (Default):** Sensor readings that cannot be overwritten by the user (like temperature, humidity, battery level, or light intensity). The AI can report the value, but will never attempt to "set" it.
- **`"readWrite"`:** A setting or state that can both be read and modified by the AI (like `targetTemperature`, `alarmThreshold`, or `volume`).
- **`"writeOnly"`:** A write target that cannot be queried as a sensor reading.

> [!IMPORTANT]
> If `access` is omitted, ARIA treats the variable as **`readOnly`** for safety. Never mark a physical sensor reading as `readWrite` unless your hardware firmware explicitly handles setting that value!

---

### Events: Spontaneous Device Alerts

An **Event** is an unprompted notice the board sends over the serial cable when something occurs in the real world:

```json
{
  "id": "motion_detected",
  "name": "PIR Motion Detected",
  "description": "Fired when the passive infrared sensor detects movement in the room.",
  "dangerLevel": "low"
}
```

When an event arrives, ARIA can either ignore it, show an Android notification, or pass it to the AI to decide how to respond (based on your **Hardware Events** setting).

---

### Integrations: Webhook & Automation Allow-lists

By default, an AI will not call random external webhooks unless the active profile explicitly authorizes them. The `integrations` section lists the IDs of registered webhooks permitted for this device:

```json
{
  "integrations": {
    "webhooks": {
      "actions": ["send_phone_alert", "log_to_sheets"]
    }
  }
}
```

---

### Complete Example Profiles

#### Example 1: Moisture & LED Demo Profile
*This profile accompanies the built-in ARIA tutorial demo.*

```json
{
  "schemaVersion": 2,
  "device": {
    "id": "moisture-led-demo",
    "name": "Moisture and LED Demo",
    "protocolVersion": 2,
    "baudRate": 115200
  },
  "actions": [
    {
      "id": "led_on",
      "name": "Turn onboard LED on",
      "description": "Switches on the built-in status LED on the microcontroller board.",
      "params": [],
      "returns": {
        "type": "bool",
        "description": "True if light turned on"
      }
    },
    {
      "id": "led_off",
      "name": "Turn onboard LED off",
      "description": "Switches off the built-in status LED on the microcontroller board.",
      "params": [],
      "returns": {
        "type": "bool",
        "description": "True if light turned off"
      }
    }
  ],
  "variables": [
    {
      "id": "moisturePct",
      "name": "Simulated moisture",
      "aliases": ["soil moisture", "moisture level", "water level"],
      "description": "A simulated test reading fluctuating between 25% and 75%. No physical soil probe is attached.",
      "type": "float",
      "unit": "%",
      "precision": 1,
      "min": 0,
      "max": 100,
      "access": "readOnly",
      "instructions": [
        "Always inform the user that this value is simulated test data."
      ]
    }
  ],
  "events": []
}
```

---

#### Example 2: Smart Garden / Greenhouse Profile

```json
{
  "schemaVersion": 2,
  "device": {
    "id": "greenhouse-controller",
    "name": "Greenhouse Climate Controller",
    "protocolVersion": 2,
    "baudRate": 115200
  },
  "actions": [
    {
      "id": "run_water_pump",
      "name": "Water Plants",
      "description": "Runs the irrigation water pump for a specified number of seconds.",
      "params": [
        {
          "id": "durationSeconds",
          "name": "Duration in Seconds",
          "type": "int",
          "min": 1,
          "max": 30,
          "default": 5,
          "required": true,
          "description": "How long to run the water pump. Maximum safe runtime is 30 seconds."
        }
      ],
      "returns": { "type": "bool" },
      "dangerLevel": "medium"
    },
    {
      "id": "set_fan_state",
      "name": "Set Exhaust Fan",
      "description": "Turns the ventilation fan on or off.",
      "params": [
        {
          "id": "power",
          "name": "Fan Power",
          "type": "bool",
          "required": true,
          "description": "True for on, false for off."
        }
      ],
      "returns": { "type": "bool" }
    }
  ],
  "variables": [
    {
      "id": "soilMoisture",
      "name": "Soil Moisture",
      "aliases": ["dirt moisture", "plant hydration"],
      "description": "Capacitive soil probe reading. Below 30% indicates dry soil; above 70% indicates soaked soil.",
      "type": "float",
      "unit": "%",
      "precision": 1,
      "min": 0,
      "max": 100,
      "access": "readOnly"
    },
    {
      "id": "airTempC",
      "name": "Air Temperature",
      "description": "Greenhouse ambient temperature in Celsius.",
      "type": "float",
      "unit": "°C",
      "precision": 1,
      "access": "readOnly"
    },
    {
      "id": "targetHumidity",
      "name": "Target Humidity Setting",
      "description": "The desired humidity setpoint maintained by the controller.",
      "type": "int",
      "unit": "%",
      "min": 30,
      "max": 90,
      "default": 60,
      "access": "readWrite"
    }
  ],
  "events": [
    {
      "id": "water_tank_empty",
      "name": "Water Tank Low Level",
      "description": "Fired when the reservoir float switch drops to minimum.",
      "dangerLevel": "high"
    }
  ],
  "integrations": {
    "webhooks": {
      "actions": ["garden_alert_webhook"]
    }
  }
}
```

---

#### Example 3: Mobile Rover / Obstacle Buggy Profile

```json
{
  "schemaVersion": 2,
  "device": {
    "id": "rover-bot-v1",
    "name": "Explorer Rover",
    "protocolVersion": 2,
    "baudRate": 115200
  },
  "actions": [
    {
      "id": "drive",
      "name": "Drive Motors",
      "description": "Commands the rover to move in a direction for a duration in milliseconds.",
      "params": [
        {
          "id": "direction",
          "name": "Direction",
          "type": "enum",
          "values": ["forward", "backward", "left", "right", "stop"],
          "default": "forward",
          "required": true
        },
        {
          "id": "speed",
          "name": "Motor Speed",
          "type": "int",
          "min": 50,
          "max": 255,
          "default": 180,
          "required": true
        },
        {
          "id": "durationMs",
          "name": "Duration in Milliseconds",
          "type": "int",
          "min": 100,
          "max": 5000,
          "default": 1000,
          "required": true
        }
      ],
      "returns": { "type": "bool" }
    },
    {
      "id": "honk_horn",
      "name": "Sound Buzzer Horn",
      "description": "Sounds the piezo buzzer for audible signaling.",
      "params": [
        { "id": "beeps", "name": "Number of Beeps", "type": "int", "min": 1, "max": 5, "default": 2 }
      ],
      "returns": { "type": "bool" }
    }
  ],
  "variables": [
    {
      "id": "frontDistanceCm",
      "name": "Front Ultrasonic Distance",
      "aliases": ["distance", "obstacle distance", "clearance"],
      "description": "Distance to the nearest object in front of the rover in centimeters.",
      "type": "float",
      "unit": "cm",
      "precision": 1,
      "min": 2,
      "max": 400,
      "access": "readOnly"
    },
    {
      "id": "batteryVolts",
      "name": "Battery Voltage",
      "description": "Current LiPo battery voltage. 7.4V nominal; below 6.6V requires charging.",
      "type": "float",
      "unit": "V",
      "precision": 2,
      "access": "readOnly"
    }
  ],
  "events": [
    {
      "id": "collision_imminent",
      "name": "Obstacle Too Close",
      "description": "Fired automatically when distance drops below 10 cm.",
      "dangerLevel": "medium"
    }
  ]
}
```

---

## Managing Profiles in the App

To open the profile manager, open the side drawer and tap **Manage Profile** (or tap the **Device profile** card on the home screen).

The screen has two tabs at the top: **Profile** and **Edit / import**.

---

### Testing Readings & Actions (Profile View)

The **Profile** tab is your live testing dashboard:

1. **Device Header:** Shows the active device name, ID, and baud rate. If hardware is connected, a search icon allows you to re-discover features.
2. **Actions List:** Every action in the profile is shown with its name, ID, and parameter count.
   - Tap the **Run `[▶]`** button next to an action.
   - ARIA immediately transmits the action command across the USB cable using default parameter values.
   - An alert appears stating whether the board accepted the command.
   - *This allows you to confirm that a physical LED or motor works without needing the AI!*
3. **Variables List:** Every variable is shown with its name, ID, data type, unit, and **Current Value**.
   - Tap **Read `[↻]`** to query the hardware for an updated sensor reading.
   - If the variable has `access: "readWrite"`, a **Set `[sliders]`** button is also available to write values.

---

### Using the Visual Capability Builder

Tap the **Edit / import** tab. At the top of the screen is the **Visual Capability Builder**:

1. **Device Details Card:**
   - Tap **Edit** to change the Device ID, Display Name, Protocol Version, or Baud Rate without touching code. Tap **Save Device Details**.
2. **Add Action Form:**
   - Tap **Add Action**.
   - Fill in Action Name (e.g. `"Open Garage"`), Action ID (e.g. `open_garage`), Result Type (e.g. `BOOL`), Unit, and Description.
   - Tap **Save Action in Device Profile**.
3. **Add Variable Form:**
   - Tap **Add Variable**.
   - Fill in Variable Name (e.g. `"Water Tank Level"`), Variable ID (e.g. `tank_level`), Type (e.g. `FLOAT`), Unit (e.g. `L`), and Access (`READ ONLY`, `WRITE ONLY`, or `READ / WRITE`).
   - Tap **Save Variable in Device Profile**.
4. **Edit / Delete Buttons:** Every listed action and variable features an **Edit `[✎]`** icon to modify it and a **Trash `[🗑]`** icon to remove it.

---

### Editing Raw JSON / YAML & Formatting

Below the visual builder is the **Portable Profile Editor**:

- **Text Box:** Contains the full JSON or YAML code of your profile.
- **Importing a File:** If someone sent you an `aria.json` file, open it in any text editor, copy all text, paste it into this box, and tap **Save JSON**.
- **Action Buttons:**
  - **Save JSON:** Validates the text against Schema v2 and saves it locally. If you made a syntax error (like a missing comma), a clear error message identifies the exact issue.
  - **Save YAML:** Validates and saves YAML-formatted text.
  - **Format JSON / Format YAML:** Automatically beautifies, indents, and formats your text for easy reading.

---

### Auto Discover Device

If your Arduino board is running firmware programmed with the ARIA Arduino Library, you don't even have to type a profile:

1. Connect the board via USB and verify status is **Connected**.
2. Go to **Manage Profile** (Profile tab).
3. Tap **Auto Discover Device**.
4. ARIA sends a query command to the microcontroller. The board replies with its list of registered actions, variables, and events.
5. ARIA constructs a brand-new profile automatically! You can then go to the Edit tab to customize friendly names, units, and descriptions.

---

### Saved Profile vs. Discovered Device Preference

At the top of the Device Profile screen is a switch: **Prefer discovered device**.

- **When Switched ON:** If the profile saved on your phone and the hardware IDs reported by the connected board differ, ARIA prioritizes the hardware's live reported definitions.
- **When Switched OFF:** ARIA keeps your custom saved profile definitions and friendly descriptions.

---

## Talking to ARIA (Voice & Chat)

### Typing Messages

Use natural phrasing. You do not need to speak in rigid computer code:

- *"What is the temperature right now?"*
- *"Turn on the onboard LED."*
- *"Is the soil dry?"*
- *"Run the water pump for 8 seconds."*
- *"Drive forward at half speed."*
- *"What sensors can this device read?"*

ARIA's AI analyzes your sentence, identifies the relevant action or variable in the device profile, and issues the exact USB command to the hardware.

---

### Manual Push-to-Talk (Microphone Button)

1. Tap the **Microphone `[mic]`** button in the bottom-right of the input card.
2. The button transforms, displaying a pulsing listening indicator. Speak your command clearly into your phone.
3. As you speak, a live transcript preview appears in the text box.
4. When you stop speaking, ARIA detects the silence and displays two controls:
   - **Send Button `[↑]` (Green/Primary):** Tap to submit your spoken message.
   - **Cancel Button `[✕]` (Red):** Tap to discard the recording.

---

### Always-On Listening & Wake Words

If you want hands-free operation (like an Amazon Echo or Google Nest), enable Wake Word detection:

1. Open **Settings** (Avatar icon in top-right).
2. Scroll to **Wake Word Detection**.
3. Toggle **Always-on listening** to **ON**.
4. **Supported Wake Phrases:**
   - *"Hey ARIA"*
   - *"OK ARIA"*
   - *"ARIA"*
5. When ARIA detects the wake word, the microphone engages automatically. Speak your instruction, then tap send (or let silence detection confirm it).

> [!NOTE]
> Always-on listening keeps the microphone active in the background and will consume more battery. Turn it off when running on battery for extended periods.

---

### Read Responses Aloud (Spoken Feedback)

To have ARIA speak its answers back to you through your phone's speaker:

1. Open **Settings**.
2. Under **Preferences**, toggle **Read responses aloud** to **ON**.
3. Whenever ARIA answers, it will synthesize clear audio speech so you don't have to look at your screen.

---

## Webhooks & MacroDroid Automations

### What a Webhook Does

A **Webhook** is an HTTP request (a message sent over your local network or the internet) that ARIA triggers when:
1. The AI assistant requests an external action (e.g. *"Log this reading to my server"*).
2. The Arduino board emits a specific hardware event (e.g. `water_tank_empty` or `door_opened`).

Furthermore, the remote service can send a JSON reply back to ARIA containing:
- Spoken words for ARIA to announce to the user.
- Actions for ARIA to transmit back to the Arduino board!

---

### Adding a Webhook in ARIA

1. Open the side drawer and tap **Webhooks**.
2. Tap **Add webhook**.
3. Fill in the fields:
   - **Webhook ID:** Short slug used by the AI (e.g. `phone_alert` or `slack_log`).
   - **Display Name:** Friendly label (e.g. `"Send Phone Notification"`).
   - **Description:** Tells the AI when this webhook should be called (e.g. `"Sends a high-priority push notification when an emergency occurs."`).
   - **Webhook URL:** The destination HTTP/HTTPS endpoint (e.g. your MacroDroid trigger URL, Home Assistant webhook, or Zapier hook).
   - **Method:** Choose **POST** (standard, sends JSON payload in request body) or **GET** (sends data in query parameters).
   - **Forward Event IDs (Optional):** Enter comma-separated event IDs (e.g. `motion_detected, tank_empty`). Whenever the board sends one of these events, ARIA calls this webhook immediately!
4. Tap **Save webhook**.
5. **Authorize in Profile:** Make sure your active device profile includes this webhook's ID under `integrations.webhooks.actions`!

---

### What Data ARIA Sends to Your Webhook

When ARIA triggers a POST webhook, it transmits a clean JSON payload:

```json
{
  "trigger": "assistant_action",
  "action": {
    "id": "phone_alert",
    "args": []
  },
  "device": {
    "id": "greenhouse-controller",
    "name": "Greenhouse Climate Controller"
  },
  "readings": {
    "soilMoisture": "24.5",
    "airTempC": "28.1"
  },
  "timestamp": "2026-10-29T15:30:00.000Z"
}
```

If triggered by a hardware event, `"trigger"` is `"device_event"`, and an `"event"` object is included with the event's ID and payload.

---

### How Webhooks Can Return Speech and Commands

If your webhook endpoint returns a JSON response, ARIA can speak a message and command the Arduino:

```json
{
  "speech": "Automation confirmed. Turning on the water pump now.",
  "actions": [
    {
      "id": "run_water_pump",
      "args": [
        { "type": "int", "value": 10 }
      ]
    }
  ],
  "variables": []
}
```

> [!IMPORTANT]
> **Safety Guarantee:** ARIA validates any returned action against your active device profile. If a webhook returns an action ID that is not listed in your profile, ARIA rejects it. An external webhook can never execute arbitrary or unlisted commands on your Arduino.

---

### MacroDroid Integration Step-by-Step

**MacroDroid** is a popular, free Android automation app. You can use it to make your phone speak, vibrate, send SMS messages, or toggle system settings when ARIA triggers it:

1. **Install MacroDroid** from the Google Play Store on your Android phone.
2. **Create a New Macro:**
   - Open MacroDroid and tap **Add Macro**.
   - **Trigger:** Tap `+` → **Connectivity** → **Web Request** (or **Webhook**).
   - Set an identifier (e.g. `aria_alert`).
   - MacroDroid will generate a unique URL, such as:
     `https://trigger.macrodroid.com/12345678-abcd-ef01-2345-6789abcdef01/aria_alert`
   - Copy this URL.
3. **Add an Action in MacroDroid:**
   - **Action:** Tap `+` → **Notification** → **Display Notification** (or **Media** → **Speak Text**).
   - Set the notification text: *"ARIA triggered a hardware alert!"*
4. **Save the Macro:** Name it and toggle it to **Enabled**.
5. **Register in ARIA:**
   - In ARIA, open **Webhooks** from the side drawer and tap **Add webhook**.
   - ID: `macrodroid_alert`
   - Name: `MacroDroid Alert`
   - URL: Paste your copied MacroDroid trigger URL.
   - Method: `POST` (or `GET` depending on your MacroDroid webhook type).
   - Tap **Save webhook**.
6. **Authorize in Profile:**
   - Open **Manage Profile** → **Edit / import**.
   - Under Integrations, check the box next to `macrodroid_alert` (or add `"macrodroid_alert"` to `integrations.webhooks.actions`).
   - Save the profile.
7. **Test It!** In ARIA's chat, type: *"Send a MacroDroid alert."* ARIA will trigger the URL, and your phone will instantly display the MacroDroid notification!

---

### The LED Off and On Loop Demo

You can test a complete closed-loop round trip between ARIA, an external webhook, and your Arduino board:

1. Ask ARIA: *"Turn the LED off."* The Arduino switches off its onboard LED.
2. Set your webhook endpoint (or automation server) to listen for the `led_off` action.
3. When the server receives the notification that the light was turned off, have it reply with:
   ```json
   {
     "speech": "Turning the LED back on for you.",
     "actions": [{ "id": "led_on", "args": [] }]
   }
   ```
4. ARIA speaks the phrase and immediately issues the `led_on` command across the USB cable, turning the light back on automatically!

---

## App Settings & Preferences

Tap the **Avatar icon `[(M)]`** in the top-right header to open the Settings sheet:

### Appearance & Themes
- **Light:** Clean white and light-grey background.
- **Dark:** OLED-friendly deep dark background with high-contrast accents.
- **Auto:** Automatically matches your Android phone's system light/dark mode.

### Hardware Event Handling Policies
When your Arduino sends an unsolicited event message (e.g. a button press or sensor alarm), how should ARIA respond?
- **Ignore (`off`):** Discards event messages silently.
- **Notify Only (`notify`):** Displays a banner in the chat announcing the event name and details.
- **AI Auto-Handle (`auto`):** Forwards the event directly to your active AI provider. The AI analyzes the event, explains what occurred in natural language, and can automatically invoke a safe countermeasure action if the profile permits it.

### Managing Saved Data & Chat History
- **Clear Chat History:** Permanently erases all saved conversation sessions and messages from your device. *(Cannot be undone).*

### Legal, Privacy, and Ad Options
- **Ad Privacy Choices:** If you are located in the European Economic Area (EEA), UK, or other regulated regions, tap this to review or alter your consent choices for Google AdMob rewarded ads.
- **About ARIA:** View app version number, license information, and architecture summary.
- **Privacy Policy & Terms of Service:** View full legal documentation directly inside the built-in modal viewer.
- **Official Website:** Opens the project repository and website.

---

## Comprehensive Troubleshooting Guide

### 1. USB Connection Issues

#### Problem: Status stays "Disconnected" or "Error"
- **Check Data Cable:** Many cheap USB cables are designed solely for charging and lack physical internal data wires. Swap the cable for a verified data sync cable.
- **OTG Adapter:** If using a USB-C to USB-A adapter, verify it is an **OTG adapter**. Passive non-OTG adapters will not trigger USB Host mode on Android.
- **Serial Port Clashing:** Close Arduino IDE's Serial Monitor, PuTTY, or any other serial communication software on connected computers or phones.
- **Unplug and Replug:** Disconnect the USB cable, wait 3 seconds, plug it back in, and tap **Connect** in the side drawer.

#### Problem: Arduino permission dialog does not appear
- Go to Android **Settings** → **Apps** → **ARIA** → **Permissions** and check USB permissions.
- On some phone brands (e.g. OnePlus, Oppo, Vivo, Xiaomi), you must enable **OTG Connection** manually in Android System Settings (it automatically switches off after 10 minutes of inactivity).

---

### 2. AI & Provider Issues

#### Problem: AI says "Network error" or does not answer
- **Check Internet:** Verify your phone has active Wi-Fi or mobile data.
- **Check API Key:** Ensure there are no leading or trailing spaces in your API key.
- **Billing / Credits:** Many providers (like OpenAI or Anthropic) require payment details or pre-loaded credits before their API keys work, even if you have a consumer web subscription.
- **Model Name Typo:** Ensure the model name is spelled correctly (e.g. `gpt-4o-mini`, not `gpt-4-mini`).

#### Problem: Ollama connection fails on phone
- **Wrong Address:** Ensure you are NOT using `127.0.0.1`. Use your computer's local network IP address (e.g. `http://192.168.1.150:11434`).
- **Ollama Binding:** By default, Ollama only listens to connections from the computer itself. On your computer, set the environment variable `OLLAMA_HOST=0.0.0.0` and restart Ollama so it accepts connections from your phone.
- **Same Wi-Fi Network:** Ensure your phone and computer are connected to the exact same Wi-Fi router, and that "AP Isolation" / "Client Isolation" is turned off on your router.

---

### 3. Hardware & Action Issues

#### Problem: AI says "Action unavailable"
- Open **Manage Profile** (Profile tab) and verify the action is listed in the profile.
- Verify the action ID matches what your Arduino firmware expects.

#### Problem: AI says it ran the action, but nothing physically happened
- **Baud Rate Mismatch:** Open **Manage Profile** and check `device.baudRate`. It must match the number in your Arduino sketch's `Serial.begin(115200);`. If the rates differ, messages turn into unreadable garbage.
- **Manual Test:** Go to **Manage Profile** → tap the **Run** button next to the action. If the physical light or motor does not move during a manual test, the issue is in your Arduino wiring or sketch code, not in the AI!
- **Power Supply:** Motors, servos, and pumps often draw more electrical current than a phone's USB port can deliver. Power high-draw components using an external battery pack or power supply with a common ground.

---

### 4. Voice Recognition Issues

#### Problem: Tapping the mic button does nothing
- Verify that **Microphone Permission** is set to **Allow** in Android App Settings.
- If speech recognition fails repeatedly, check that your phone's default Google Speech Recognition / Voice Typing engine is updated in the Google Play Store.

---

### 5. Webhook & MacroDroid Issues

#### Problem: Webhook never fires
- Verify the webhook ID is listed under `integrations.webhooks.actions` in your active device profile.
- Open the webhook's URL in a browser on your phone to confirm the endpoint is reachable.
- If using MacroDroid, verify that the macro is toggled to **Enabled** and that your phone has battery optimization disabled for MacroDroid.

---

## Safety, Privacy, and Cost Considerations

### Physical Safety Warnings
> [!CAUTION]
> **Never use AI as the sole safety-critical controller for hazardous equipment.**
> AI language models can make mistakes, hallucinate readings, or misinterpret speech.
> - **Never** connect high-voltage mains AC electricity (110V/220V), industrial machinery, medical devices, door locks, or heavy heating elements directly to an AI-controlled relay without independent hardware limit switches, physical fuses, and manual emergency shutoff buttons.
> - Always test your Arduino firmware thoroughly using the manual **Run** buttons in **Manage Profile** before letting the AI invoke commands.

### Privacy & API Keys
- Your API keys are stored locally on your device in Android Encrypted Secure Storage. They are never transmitted to any third-party server other than the specific AI provider you select.
- When sending a message to a cloud AI provider (like OpenAI or Google), your prompt, the names of your profile's sensors, and current readings are sent to that provider to process the request under their respective privacy policies.
- For complete privacy where no data leaves your local room, use **Ollama** on your local network or **Local AI** on-device models.

### Privacy Policy & Contact
- The official ARIA Privacy Policy can be reviewed at:  
  **<https://abhyanshac.github.io/AbhyanshAc/Privacy-Policy.html>**
- For questions, feedback, or support, contact:  
  **`omsjsr@outlook.com`**
