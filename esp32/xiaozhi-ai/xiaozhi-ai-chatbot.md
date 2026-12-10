# Xiaozhi AI ESP32-S3 Breadboard Guide

This guide walks through assembling, wiring, flashing, connecting, and configuring a Xiaozhi AI voice assistant using an ESP32-S3.

## Before you start

- Use an ESP32-S3 DevKit and the **Basic S3 breadboard / 128×32 OLED** firmware.
- The ESP32-S3 supports 2.4 GHz Wi-Fi only. Do not use a 5 GHz-only network.
- Use a USB-C cable that supports data transfer, not a charge-only cable.
- Work on a non-conductive surface and disconnect power before changing wires.

## Parts

### Required hardware

- [ESP32-S3-DevKitC-1, N16R8](https://www.amazon.com/dp/B0D93FL5NR)
- [128×32 OLED display](https://www.amazon.com/dp/B07WPCPM5H)
- [Speaker](https://www.amazon.com/dp/B0FLK2PVKS)
- [INMP441-style CS-43434 microphone](https://www.amazon.com/dp/B0GWWX4XF9)
- [MAX98357A I2S amplifier](https://www.amazon.com/dp/B0B5TTJC1M)
- [Breadboard](https://www.amazon.com/dp/B07LFD4LT6)
- [Male-to-male jumper wires](https://www.amazon.com/dp/B0F8VDMHRT)

### Optional soldering tools

- [Soldering flux](https://www.amazon.com/dp/B008ZIV85A)
- [Soldering station](https://www.amazon.com/X-Tronic-3060-PRO-Soldering-Station-Tweezers/dp/B086DTV28M/)
- [Solder wick](https://www.amazon.com/dp/B0962XQ4HH)

> **Testing tip:** Place the board and components on the breadboard and connect them with jumper wires before soldering. Excess solder or solder bridges can prevent components from working.

## Official reference

The Xiaozhi breadboard wiring page is the authoritative pin reference:

- [ESP32-S3 breadboard hardware guide](https://docs.xiaozhi.me/en/hardware/breadboard-esp32-s3.html)
- [Firmware flashing guide](https://docs.xiaozhi.me/en/firmware/flashing.html)
- [Wi-Fi and binding guide](https://docs.xiaozhi.me/en/getting-started/wifi-and-binding.html)
- [Xiaozhi console](https://docs.xiaozhi.me/en/console/)

YouTube videos may show older boards, firmware versions, or different parts. Use the official wiring page when there is a disagreement.

# 1. Assemble and wire the hardware

## 1.1 Prepare the breadboard

1. Place the ESP32-S3 across the breadboard so that neither set of pins shorts against the other set.
2. Disconnect USB power while wiring.
3. Use one jumper wire for each individual connection.
4. Follow the [official ESP32-S3 breadboard wiring reference](https://docs.xiaozhi.me/en/hardware/breadboard-esp32-s3.html) and use the matching GPIO label on your board.

### Breadboard assembly photo

![Breadboard assembly reference](./media/breadboard-wiring.png)

### Position-matched wiring diagram (Mermaid, reference only, check official guide and source code for board type and pin connections)

> Read the diagram from left to right to match the breadboard photo: OLED and speaker on the left, ESP32-S3 in the center, and microphone/amplifier on the right. Both USB-C ports are shown at the bottom of the board. Use USB-C **A** for this guide: it provides 5V power and USB data for flashing. USB-C **B** is shown for board completeness and must not be powered at the same time unless the board documentation explicitly allows it.

```mermaid
%%{init: {"theme":"base", "themeVariables":{"fontSize":"21px","primaryTextColor":"#0f172a","lineColor":"#334155","clusterBkg":"#f8fafc","clusterBorder":"#64748b"}, "flowchart":{"nodeSpacing":55,"rankSpacing":140,"curve":"linear"}}}%%
flowchart LR

    subgraph SPKBOX[Speaker — upper left]
        direction LR
        SPK_PLUS[SPK+ / OUT+]
        SPK_MINUS[SPK− / OUT−]
    end

    subgraph OLED[OLED — lower left of breadboard]
        direction TB
        OLED_VCC[VCC]
        OLED_GND[GND]
        OLED_SDA[SDA]
        OLED_SCL[SCL]
    end

    subgraph ESP32[ESP32-S3 DevKitC-1 — center]
        direction TB
        subgraph ESP_POWER[Power and ground pins]
            direction LR
            E33[3V3]
            E5V[5V]
            EGND[GND]
        end
        subgraph ESP_MIC[Microphone GPIO pins]
            direction LR
            E4[GPIO4<br/>MIC WS]
            E5[GPIO5<br/>MIC SCK]
            E6[GPIO6<br/>MIC SD]
        end
        subgraph ESP_AMP[Amplifier GPIO pins]
            direction LR
            E7[GPIO7<br/>AMP DIN]
            E15[GPIO15<br/>AMP BCLK]
            E16[GPIO16<br/>AMP LRC]
        end
        subgraph ESP_OLED[OLED GPIO pins]
            direction LR
            E41[GPIO41<br/>OLED SDA]
            E42[GPIO42<br/>OLED SCL]
        end
        subgraph ESP_USB[USB-C ports — bottom of board]
            direction LR
            UA[USB-C A<br/>DATA + 5V — USE]
            UB[USB-C B<br/>BOARD USB/PERIPHERAL]
        end
    end

    subgraph MIC[Microphone — lower right of breadboard]
        direction TB
        MIC_VDD[VDD]
        MIC_GND[GND]
        MIC_WS[WS / LRCLK]
        MIC_SCK[SCK / BCLK]
        MIC_SD[SD / DIN]
        MIC_LR[L/R]
    end

    subgraph AMP[MAX98357A amplifier — upper right]
        direction TB
        AMP_VIN[VIN]
        AMP_GND[GND]
        AMP_DIN[DIN]
        AMP_BCLK[BCLK]
        AMP_LRC[LRC]
        AMP_PLUS[SPK+ / OUT+]
        AMP_MINUS[SPK− / OUT−]
    end

    subgraph USBCABLE[Computer connection]
        CABLE[USB-C data cable<br/>5V + D− / D+]
    end

    E33 ==>|1 — red: 3V3| OLED_VCC
    EGND ==>|2 — black: GND| OLED_GND
    E41 ==>|3 — purple: SDA| OLED_SDA
    E42 ==>|4 — brown: SCL| OLED_SCL

    E33 ==>|5 — red: 3V3| MIC_VDD
    EGND ==>|6 — black: GND| MIC_GND
    E4 ==>|7 — orange: WS| MIC_WS
    E5 ==>|8 — yellow: SCK| MIC_SCK
    E6 ==>|9 — green: SD| MIC_SD
    EGND ==>|10 — gray: L/R low| MIC_LR

    E33 ==>|11 — red: 3V3| AMP_VIN
    EGND ==>|12 — black: GND| AMP_GND
    E7 ==>|13 — blue: DIN| AMP_DIN
    E15 ==>|14 — cyan: BCLK| AMP_BCLK
    E16 ==>|15 — brown: LRC| AMP_LRC
    AMP_PLUS ==>|16 — red: SPK+| SPK_PLUS
    AMP_MINUS ==>|17 — black: SPK−| SPK_MINUS

    CABLE ==>|USB-C A — 5V + data| UA
    UA ==>|Internal 5V rail| E5V

    linkStyle 0 stroke:#ef4444,stroke-width:6px
    linkStyle 1 stroke:#111827,stroke-width:6px
    linkStyle 2 stroke:#a855f7,stroke-width:6px
    linkStyle 3 stroke:#92400e,stroke-width:6px
    linkStyle 4 stroke:#ef4444,stroke-width:6px
    linkStyle 5 stroke:#111827,stroke-width:6px
    linkStyle 6 stroke:#f97316,stroke-width:6px
    linkStyle 7 stroke:#eab308,stroke-width:6px
    linkStyle 8 stroke:#22c55e,stroke-width:6px
    linkStyle 9 stroke:#6b7280,stroke-width:6px
    linkStyle 10 stroke:#ef4444,stroke-width:6px
    linkStyle 11 stroke:#111827,stroke-width:6px
    linkStyle 12 stroke:#3b82f6,stroke-width:6px
    linkStyle 13 stroke:#06b6d4,stroke-width:6px
    linkStyle 14 stroke:#92400e,stroke-width:6px
    linkStyle 15 stroke:#ef4444,stroke-width:6px
    linkStyle 16 stroke:#111827,stroke-width:6px
    linkStyle 17 stroke:#06b6d4,stroke-width:6px
    linkStyle 18 stroke:#ef4444,stroke-width:6px

    classDef power fill:#fee2e2,stroke:#dc2626,stroke-width:3px,color:#7f1d1d
    classDef ground fill:#e5e7eb,stroke:#111827,stroke-width:3px,color:#111827
    classDef signal fill:#dbeafe,stroke:#2563eb,stroke-width:3px,color:#1e3a8a
    classDef oled fill:#ede9fe,stroke:#7c3aed,stroke-width:3px,color:#3b0764
    classDef amp fill:#dcfce7,stroke:#16a34a,stroke-width:3px,color:#14532d
    classDef usb fill:#cffafe,stroke:#0891b2,stroke-width:3px,color:#164e63

    class E33,E5V,MIC_VDD,OLED_VCC,AMP_VIN power
    class EGND,MIC_GND,MIC_LR,OLED_GND,AMP_GND ground
    class E4,E5,E6,MIC_WS,MIC_SCK,MIC_SD,E7,E15,E16,AMP_DIN,AMP_BCLK,AMP_LRC signal
    class OLED_SDA,OLED_SCL oled
    class AMP_PLUS,AMP_MINUS,SPK_PLUS,SPK_MINUS amp
```

### Complete connection table

| Component | Component pin | Connect to |
| --- | --- | --- |
| Microphone | `VDD` | `3.3V` |
| Microphone | `GND` | `GND` |
| Microphone | `WS` / `LRCLK` | `GPIO4` |
| Microphone | `SCK` / `BCLK` | `GPIO5` |
| Microphone | `SD` / data out | `GPIO6` |
| Microphone | `L/R` | `GND` to select the left channel for this firmware configuration |
| Amplifier | `VIN` | ESP32-S3 `3V3` power pin |
| Amplifier | `GND` | `GND` |
| Amplifier | `DIN` | `GPIO7` |
| Amplifier | `BCLK` | `GPIO15` |
| Amplifier | `LRC` / `LRCK` | `GPIO16` |
| Amplifier | `+` / `-` | Speaker terminals |
| OLED | `VCC` | `3.3V` |
| OLED | `GND` | `GND` |
| OLED | `SDA` | `GPIO41` |
| OLED | `SCL` | `GPIO42` |

> Before applying power, verify that `VCC`/`VIN` and `GND` are not reversed or shorted. Always follow the silkscreen labels and pinout for the exact ESP32-S3 board revision.

## 1.2 Connect the microphone

1. Connect the microphone power pins to the correct ESP32-S3 3.3 V and ground pins.
2. Connect the microphone I2S clock, word-select, and data pins shown in the official guide.
3. Double-check every pin because some microphone modules use different labels.

## 1.3 Connect the amplifier and speaker

1. Connect the MAX98357A amplifier to the ESP32-S3 I2S output pins.
2. Connect the speaker to the amplifier output terminals.
3. Do not connect the speaker directly to the ESP32-S3 pins.

## 1.4 Connect the OLED display

1. Connect the OLED VCC pin to 3.3 V.
2. Connect the OLED GND pin to ground.
3. Connect the OLED SDA and SCL pins to the I2C pins listed in the official guide.

## 1.5 Pre-power check

Before plugging in the USB cable:

- Confirm that VCC is not connected to GND.
- Confirm that ESP32-S3 pins are not directly touching through breadboard rails.
- Verify that the microphone, amplifier, OLED, and speaker each have the wiring shown in the official guide.

# 2. Flash the ESP32-S3

## 2.1 Install Python and esptool

macOS example:

```bash
python3 --version
python3 -m pip install --upgrade esptool
```

Python 3.12 or a newer supported Python version is recommended.

## 2.2 Download the matching firmware

1. Open the [Xiaozhi firmware releases page](https://docs.xiaozhi.me/en/firmware/releases/v2.6.0.html).
2. Download:

   **Basic S3 breadboard · 128×32 OLED · ESP32-S3 · v2.6.0**

   File: `v2.6.0_bread-compact-wifi.zip`

3. Unzip the archive into `~/Downloads`.
4. Confirm that `merged-binary.bin` exists in the extracted folder.

## 2.3 Find the ESP32-S3 serial port

Connect the board with the USB-C data cable, then run:

```bash
ls /dev/cu.*
```

Look for a result similar to:

```text
/dev/cu.usbmodem111222abc
```

Save this port name. It will be used in the flash command.

## 2.4 Erase and flash the firmware

Replace the example port if your result is different:

```bash
python3 -m esptool --chip esp32s3 --port /dev/cu.usbmodem111222abc erase-flash
python3 -m esptool --chip esp32s3 --port /dev/cu.usbmodem111222abc write-flash 0x0 ~/Downloads/merged-binary.bin
```

A successful flash ends with a verified image and a hard reset.

```text
Wrote 8949712 bytes (1872112 compressed) at 0x00000000
Hash of data verified.
Hard resetting via RTS pin...
```

If the board does not enter download mode, hold **BOOT**, press and release **RESET**, then release **BOOT**, and retry the command.

# 3. Connect the device to Wi-Fi

## 3.1 Enter provisioning mode

After flashing, the ESP32-S3 should announce:

> Enter Wi-Fi configuration mode

The OLED should display a message similar to:

```text
Hotspot: Xiaozhi-12AB
URL: http://192.168.4.1
```

If Wi-Fi was previously configured, the device may skip provisioning mode.

To manually erase the stored Wi-Fi and provisioning information:

```bash
python3 -m esptool --chip esp32s3 --port /dev/cu.usbmodem111222abc erase-region 0x9000 0x6000
```

> The `0x9000` and `0x6000` values assume the default ESP-IDF partition layout. For a custom partition layout, use `idf.py erase-flash` before flashing.

## 3.2 Join the Xiaozhi hotspot

1. Open Wi-Fi settings on a phone or computer.
2. Join the hotspot shown on the OLED, such as `Xiaozhi-12AB`.
3. Open `http://192.168.4.1` in a browser.

![Xiaozhi 2.4 GHz Wi-Fi provisioning page](./media/config-to-use-ghz2.4-wifi.png)

4. Select a 2.4 GHz network.
5. Enter the Wi-Fi password.
6. Select **Connect**.

Keep the device and the router close together during the first connection.

## 3.3 Confirm a successful connection

Successful provisioning typically shows:

- The browser displays **Configuration successful!**
- The device plays a confirmation sound.
- The OLED changes to a happy face and clock or status screen.
- The `Xiaozhi-12AB` hotspot disappears.

The provisioning page will no longer be available after the ESP32-S3 joins the home network.

# 4. Bind the device in the Xiaozhi console

You need:

- An email address, such as Gmail
- A Xiaozhi console account
- A GitHub account is optional but useful if the console offers authenticated models

## 4.1 Open the console

1. Open [Xiaozhi Console](https://xiaozhi.me/console/agents).
2. Sign in.
3. Select **Add Device** or **Link new device**.
4. Enter the verification code displayed by the device or shown in the provisioning/OLED flow.

![Linking a device in the console](./media/bind-device-joi-network.png)

## 4.2 Verify the added device

The console should display the device as online and show its firmware version.

![Console device and firmware details](./media/xiaozhi-console-device-added.png)

![Agent with a connected device](./media/xiaozhi-console-configure.png)

# 5. Configure the assistant

Open the agent card, select **Configure**, and review each tab.

## 5.1 Choose a language model

Under **Model & memory**, select a language model.

Available models may include:

- Xiaozhi Lite
- Qwen 3.6
- DeepSeek V4
- Doubao Seed 2.0
- GPT-5 during internal testing

Model availability and labels can change.

![Available language models](./media/available-models.png)

## 5.2 Set the voice role and language

Under **Role**, select:

1. The conversation language.
2. A voice preset, such as `Smith (en-GB)`.
3. Optional voice or interaction customizations.

![Supported languages and voice configuration](./media/support-many-languages.png)

## 5.3 Configure optional extensions

Under **Extensions**, you can enable:

- Weather
- Music
- Knowledge Base
- Web Search
- Custom MCP endpoints

Save changes after editing.

![Agent extensions](./media/config-extensions.png)

# 6. Test the voice assistant

1. Wait until the console device status is **Online**.
2. Speak a short wake phrase, for example:

   > Hi Xiaozhi

   or:

   > Hi ESP

3. Wait for the wake response.
4. Ask a short question to test the microphone, speaker, network, and model connection.

![Xiaozhi conversation demo](./media/xiaozhi-chat-conversations-preview.gif)

https://github.com/user-attachments/assets/8d85213d-7f59-4d22-a75e-c4d8c4f5e349

**[Download or open the full MP4](./media/xiaozhi-chat-conversations.mp4)**

# Troubleshooting

## The ESP32-S3 is not listed

- Try another USB-C cable.
- Confirm the cable carries data.
- Reconnect the board.
- Run `ls /dev/cu.*` again.
- Hold BOOT and press RESET, then retry flashing.

## The Xiaozhi hotspot is not visible

- Confirm the OLED and speaker are powered.
- Erase the NVS provisioning region or erase the full flash.
- Reflash the firmware.
- Restart the ESP32-S3.

## The Wi-Fi portal cannot be opened

- Rejoin `Xiaozhi-12AB`.
- Open `http://192.168.4.1` manually.
- Disable VPN and private relay on the client device.
- Use a 2.4 GHz Wi-Fi network.

## The device remains offline in the console

- Verify that the home Wi-Fi password is correct.
- Check that the router allows internet access.
- Confirm that the device was linked with the verification code.
- Restart the ESP32-S3 and wait for the online status.

## There is no sound or no microphone input

- Check the 3.3 V and ground connections.
- Verify I2S pins in the official wiring guide.
- Confirm the speaker is on the amplifier output terminals.
- Test components individually before soldering.
- Inspect solder joints for bridges or cold joints.

# 7. Source-code pin configuration

For firmware release [v2.6.0](https://github.com/78/xiaozhi-esp32/tree/v2.6.0), the default `bread-compact-wifi` board configuration for the ESP32-S3 N16R8 is described below.

> Use this section as a source-code reference. When a module, board revision, or release differs, follow the matching `config.h` and board implementation in the firmware source.

## 7.1 OLED display (I2C)

Defined in `main/boards/bread-compact-wifi/config.h` and configured in `compact_wifi_board.cc`.

| OLED pin | ESP32-S3 pin |
| --- | --- |
| `VCC` | `3.3V` or `5V`, according to the module |
| `GND` | `GND` |
| `SDA` | `GPIO41` (`DISPLAY_SDA_PIN`) |
| `SCL` | `GPIO42` (`DISPLAY_SCL_PIN`) |

## 7.2 Microphone (I2S simplex RX)

Defined in `main/boards/bread-compact-wifi/config.h` and passed to `NoAudioCodecSimplex` in `compact_wifi_board.cc`.

| Microphone pin | ESP32-S3 pin |
| --- | --- |
| `VDD` | `3.3V` |
| `GND` | `GND` |
| `WS` / LRCLK | `GPIO4` (`AUDIO_I2S_MIC_GPIO_WS`) |
| `SCK` / BCLK | `GPIO5` (`AUDIO_I2S_MIC_GPIO_SCK`) |
| `SD` / data out | `GPIO6` (`AUDIO_I2S_MIC_GPIO_DIN`) |
| `L/R` channel | `GND` (left channel) |

## 7.3 Speaker and amplifier (I2S simplex TX)

Defined in `main/boards/bread-compact-wifi/config.h` and passed to `NoAudioCodecSimplex` in `compact_wifi_board.cc`.

| Amplifier pin | ESP32-S3 pin |
| --- | --- |
| `VIN` | ESP32-S3 `3V3` power pin |
| `GND` | `GND` |
| `DIN` / data in | `GPIO7` (`AUDIO_I2S_SPK_GPIO_DOUT`) |
| `BCLK` | `GPIO15` (`AUDIO_I2S_SPK_GPIO_BCLK`) |
| `LRC` / LRCK | `GPIO16` (`AUDIO_I2S_SPK_GPIO_LRCK`) |
| `+` / `-` | Speaker leads |

## 7.4 Onboard LED and boot button

| Board function | ESP32-S3 pin |
| --- | --- |
| Onboard LED | `GPIO48` (`BUILTIN_LED_GPIO`) |
| Boot button | `GPIO0` (`BOOT_BUTTON_GPIO`) |

# 8. Optional: use a local Ollama model

> **Status:** Experimental and not tested in this guide.

The Xiaozhi ESP32 firmware does not communicate directly with Ollama's HTTP API on port `11434`. It expects an audio pipeline that provides Streaming ASR, LLM inference, and TTS over WebSocket or MQTT/UDP.

To use a local Ollama model, run a self-hosted middleware server such as [`xiaozhi-esp32-server`](https://github.com/xinnan-tech/xiaozhi-esp32-server). The server connects the ESP32-S3 to the Ollama runtime.

## 8.1 Architecture

```text
ESP32-S3 (xiaozhi-esp32)
        │  Opus audio over WebSocket or MQTT/UDP
        ▼
xiaozhi-esp32-server
        ├── Speech-to-text: FunASR or Whisper
        ├── LLM: Ollama
        │         http://127.0.0.1:11434
        └── Text-to-speech: EdgeTTS, FishSpeech, Kokoro, or another provider
```

## 8.2 Set up the local server

1. **Expose Ollama to the local network if required.**

   Run Ollama on `0.0.0.0:11434`:

   ```bash
   OLLAMA_HOST=0.0.0.0:11434 ollama serve
   ```

   Download a model, for example:

   ```bash
   ollama pull qwen2.5
   ollama pull llama3.2
   ```

2. **Deploy `xiaozhi-esp32-server`.**

   Clone the server repository and deploy it with Docker or the standalone Python setup:

   ```bash
   git clone https://github.com/xinnan-tech/xiaozhi-esp32-server.git
   ```

3. **Configure Ollama as the LLM provider.**

   In `config.yaml` or the server's web administration page:

   - Set the LLM provider to `Ollama`.
   - Set `base_url` to `http://localhost:11434` when Ollama and the server run on the same host.
   - Set `base_url` to `http://host.docker.internal:11434` when Ollama runs on the host and the server runs in Docker.
   - Set `model_name` to the exact Ollama model name, such as `qwen2.5` or `llama3.2`.

4. **Configure ASR and TTS.**

   An optional local-only stack could use:

   - FunASR or Whisper for speech-to-text.
   - Ollama for language-model inference.
   - FishSpeech, GPT-SoVITS, or PaddleSpeech for text-to-speech.

   Network isolation may be possible when all three services run on the same local network.

## 8.3 Point the ESP32-S3 to the local server

### Using firmware source

Compile the firmware with `idf.py menuconfig` and update the Xiaozhi OTA and WebSocket server settings.

Replace the example addresses with the actual local server address:

```text
OTA:         http://<your-local-ip>:8003/xiaozhi/ota/
WebSocket:   ws://<your-local-ip>:8000/xiaozhi/v1/
```

### Using prebuilt firmware

Open the ESP32-S3 captive-portal setup page after first boot. If the firmware build supports custom endpoints, enter the local OTA or WebSocket server address.

## 8.4 Practical tips for local inference

- Choose a fast, tool-capable model. A response delay longer than roughly one second can make the assistant feel sluggish.
- `qwen2.5:7b` and `qwen3:8b` are examples of models that may provide good tool-calling and latency characteristics.
- Keep system prompts and conversation context moderate. Shorter prompts reduce inference and network latency.
- Start with a context size of `4096` or `8192` tokens and adjust based on available memory.
- Verify firewall, Docker networking, and Ollama binding settings if the server cannot reach Ollama.
