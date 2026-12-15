# Smart Mirror 

**Group Members** - Alina Patel (ap2599), Pallavi Srinivas (ps2269), Abiola Bolaji (ab3394), Pallavi Khanna (pk633)

## Overview

We created a smart mirror that encourages users to practice self-care through three modes: Confident, Calm, and Stretch.

#### 1. Confident Mode
Confident Mode presents users with affirmations to recite out loud and advances to the next affirmation only after the user repeats the current one.

#### 2. Calm Mode
Calm Mode guides users through box breathing exercises.

#### 3. Stretch Mode
Stretch Mode provides guided stretches and encourages users to take a break and move their bodies.

Users can access these modes by performing different hand gestures in front of the mirror’s camera. To make the interactions more intuitive, we incorporated LED lights around the mirror’s frame to provide visual feedback. These lights flash or change colors in response to the user's gestures, indicating that the mirror has recognized their input and is transitioning to the next screen.

## Ideation

Prior to building anything or starting the design process, our first step was to identify the interactive device that we wanted to build. We came up with two potential option:

**Interactive Coffee Table:** Coffee table with interactive features that promote socialization and community within large groups of people in a party setting

- **Problem:** Cliques form easily in party settings, with people gravitating towards those they may be familiar with and not expanding their circles and meeting new people
- **Approach:** Games prove to be fool proof way to foster connection and community between people and promote comfortability
- **Idea:** Coffee table that has games to bring in groups of people (who are using the table)

**Interactive Affirmations Mirror:** A smart mirror that has two modes: confident and calm.

_Interface:_ water lilies floating by the bottom of the mirror (tabletop arch mirror) that either begin to bloom (open) as the user moves through the interaction, or closes. There would be an LED outline on the outside of the mirror that gradually glows brighter or darker/into a different color depending on the mode.

  - **Mode 1: Confident**
    - The mirror displays one affirmation at a time and invites the user to say it aloud twice. Voice detection could register each repetition, with a touch or button option if voice sensing is unreliable.
    - As the user completes about 5–7 affirmations, the water lilies gradually open and the mirror’s warm pink or golden outline grows brighter.
    - At the end, the pond reaches its fullest bloom and the mirror gives a brief, encouraging message.
  - **Mode 2: Calm**
    - The mirror guides the user through a few slow breathing cycles, with a simple cue for when to inhale, hold, and exhale.
    - The user follows the cues at their own pace. As the session continues, the outline light gradually softens and dims from blueish-purple lights to no light, while the pond becomes still and the lilies gently close.
    - The scene can shift toward a quieter, nighttime look, with subtle stars or fireflies, then end with a gentle prompt to wind down or return to their day.

<p align="center">
  <img width="600" alt="Screenshot" src="https://github.com/user-attachments/assets/9bda2624-e86f-4ab5-93b9-bdd1cf21b24a" />
</p>


After doing some research for both of these devices and concepts, we decided to go with the interactive affirmations mirror because the scope of this concept was more defined and it focused on one theme versus the interactive coffee table as it had multiple use cases. Given the time and resources we had, we decided that the interactive affirmations mirror was more feasible.

## Plan

In order to understand how to create the mirror and ensure that we built the final product by the deadline, we created a plan which states our timeline, how we plan to build the mirror, the materials needed, and a fall-back plan.

**1. Roles for Each Team Member**

- Pallavi Khanna - Hardware (building the mirror), helping out with storyboarding and UI and animations
- Pallavi Srinivas - storyboarding/UI design, visuals/animations using p5.js (generative art pieces as animations on interactive mirror), hardware
- Alina Patel - experience design, visuals/animations, hardware support
- Abiola Bolaji - hardware and physical engineering

**2. The Big Idea**

A smart mirror that has two modes: confident and calm.

Interface: water lilies floating by the bottom of the mirror (tabletop arch mirror) that either begin to bloom (open) as the user moves through the interaction, or closes. There would be an LED outline on the outside of the mirror that gradually glows brighter or darker/into a different color depending on the mode.

**3. The Project Timeline**

| Milestone | Date |
| :--- | :--- |
| Experience design / visuals | November 30 |
| Hardware | December 5 |
| Iterative testing | December 5–10 |
| Final presentation | December 7 |
| Documentation | December 14 |

**4. Hardware & Materials**

*Mirror and display*
- 18 × 24-inch two-way mirror acrylic
- HDMI monitor (we used an ASUS monitor, stood on its side behind the mirror)
- Micro-HDMI-to-HDMI cable to connect the Raspberry Pi 5 to the monitor

*Electronics and interaction*
- Raspberry Pi 5
- MicroSD card, 32 GB or larger
- USB-C power supply for the Pi
- 5 V addressable RGB LED strip. We planned about 2.5 m at 30 LEDs/m and ended up using a full 5 m reel at 60 LEDs/m (300 LEDs).
- 5 V 5 A power supply for the LED strip
- USB webcam with a built-in microphone (gestures and voice)
- 2 push buttons (backup input)

*Frame*
- Plywood, screws, and a metal bracket to hold the monitor

**5. Fallback Plan**

Interactive coffee table with a concrete musical interaction (streaming/music reactive LEDs/music visualizer)

## Design Process 

#### 1. Storyboarding

We created interaction storyboards to map out the user experience for each of the mirror's three modes. These helped us visualize how users would select a mode through hand gestures, interact with the on-screen instructions, and receive feedback through the animations and LED lights.

<p align="center">
  <img width="600" alt="Screenshot 2026-12-14 at 3 57 31 PM" src="https://github.com/user-attachments/assets/1f2b85cd-5e20-44ae-94c3-3340483d9d4e" />
</p>

<p align="center">
  <img width="600" alt="Screenshot 2026-12-14 at 4 01 49 PM" src="https://github.com/user-attachments/assets/218c0b41-5804-4322-9a30-684a1b9dd8ba" />
</p>

<p align="center">
  <img width="600" alt="Screenshot 2026-12-14 at 4 02 05 PM" src="https://github.com/user-attachments/assets/190daf14-f5e2-4cc4-96e5-facf0c5a2f25" />
</p>

#### 2. Creating the Visuals

We agreed upon the visuals after discussing and hashing out the storyboard and knew that we were going for calming visuals that supported the feeling of guided meditation and self-help. Instead of creating key-frame animations for every possible state, we recognized that utilizing generative art would be the best way to develop interactive animation visuals that responded to a variety of different types of input.

As a team, we decided to utilize p5.js, a web-based generative art platform that enables us to make designs that are responsive to various different types of input. We leveraged Claude Code to help generate code to make our visualizations. The initial component we designed were the lotus visuals, as we wanted them to open and close when prompted. The lighting and colors used to depict the lotuses during different times of day and modes smoothly changed as the user went between modes. While the lotus visualization was perfected, the visualizations didn’t yet include the different modes that we aimed to include, notably Confident, Calm, Stretch.

<p align="center">
  <img width="600" alt="Screenshot 2026-12-14 at 4 09 40 PM" src="https://github.com/user-attachments/assets/228ecdcd-e508-4bbc-bfaf-cd0751e0ff44" />
</p>

We added modes for Confident and Calm to induce the user to repeat positive affirmations and practice mindful breathing. In the Confident mode, the mic on the device picks up on the audio the user is saying and checks if it matches the affirmation on the screen, only then does the next affirmation appear.

Upon testing on the Pi and playing the visualizer on the monitor, we realized that we needed to rotate the visualization by 90 degrees to fill the entire screen; we tried altering the setting, but we found this method to be the easiest and most intuitive. We also tested by putting the mirror in front of it to get a feel for what the overall device looked and felt like from a user's perspective.

<p align="center">
  <img width="600" alt="Screenshot 2026-12-14 at 4 13 04 PM" src="https://github.com/user-attachments/assets/274bbbd0-dee9-4ec4-8937-09dcf9944063" />
</p>

We noticed that although the visualizations looked nice on a normal computer screen and the monitor, it was far too dull to easily be seen through the two-way mirror. To improve this, we enhanced the colors in the visualization to make them even brighter and vibrant, as this will inevitably become duller once we construct the frame and add our two way mirror again.

<p align="center">
  <img width="600" alt="Screenshot 2026-12-14 at 4 30 46 PM" src="https://github.com/user-attachments/assets/fb820938-2cf9-46e7-9607-e6fe2e93373c" />
</p>

**Visualizer:** <https://editor.p5js.org/pallvisrinivas/sketches/MJa5ypkMr>

#### 3. Making the Pi interactive

A p5 sketch in a browser can't read a camera gesture, use GPIO buttons, drive an LED strip, or recognize speech offline. The browser's speech API needs Google's cloud service and doesn't work inside the Pi's kiosk browser. To connect the sketch to the hardware, we run it inside [MagicMirror² v2.38](https://github.com/MagicMirrorOrg/MagicMirror) with a custom module, [`MMM-LilyMirror`](https://github.com/9JAyemi/Interactive-Lab-Hub/tree/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror), that links it to the Pi's sensors and lights.

#### The interaction flow

```
           thumbs up                         fist / thumbs up / open palm
  IDLE  ─────────────►  MENU  ─────────────────────────────────────────►  CONFIDENT / CALM / STRETCH
  affirmation every     "How do you want to feel?"                        │
  15 s, LEDs cycle      back to IDLE after 60 s with no input            │ thumbs down
     ▲                     ▲                                              │
     │                     └──────────────────────────────────────────────┘
     └──────────── "Carry this with you today" / "Well done" ────────────┘
```

| Mode | Gesture | What happens |
| :--- | :--- | :--- |
| **Confident** | ✊ Fist | Five affirmations ("I am loved", "I am successful", "I am intelligent", "I am capable", "I am strong") appear one at a time. When the mirror hears the last word, the LEDs blink, the lilies open a little more, and the lights move from pink to gold. It ends with "Carry this with you today". |
| **Calm** | 👍 Thumbs up | Five rounds of breathing (inhale 4 s, hold 4 s, exhale 5 s) with a circle that grows and shrinks. The scene switches to night, the lilies close a little after each round, and the periwinkle lights dim. Soft music fades in. |
| **Stretch** | ✋ Open palm | Four stretches (neck left, neck right, overhead reach, chest opener). Each has 5 s to get into position and a 30 s hold with a countdown ring, while the LEDs fill up both sides of the frame. |

A 👎 thumbs down leaves any mode and returns to the menu.

| Input | Detected by | Meaning |
| :--- | :--- | :--- |
| 👍 Thumbs up | Camera (MediaPipe hands) | Button **A**: wake, choose Calm, next |
| 👎 Thumbs down | Camera | Button **B**: back / exit |
| ✋ Open palm | Camera | Button **C**: choose Stretch |
| ✊ Fist | Camera | Button **D**: choose Confident |
| Saying the affirmation | Webcam microphone (offline speech) | Moves to the next affirmation in Confident |
| Push buttons | GPIO17 / GPIO27 | Buttons A / B (backup) |
| Keyboard `A` `B` `C` `D` | Keyboard | Testing without hardware |

#### System architecture

```
 INPUT                         COMPUTATION (Raspberry Pi 5)                              OUTPUT
 ─────                         ───────────────────────────                               ──────
                       ┌───────────────────── MagicMirror² (Electron) ─────────────────────┐
                       │                                                                    │
                       │  MMM-LilyMirror.js (browser side)                                  │
                       │    └─ iframe: sketch/index.html                                    │
                       │         ├─ mirror-bridge.js  (stands in for the Web Speech API)    │   HDMI ──► monitor behind
                       │         └─ sketch.js         (p5.js lilies, flow, getLedState())   │──────────► two-way acrylic
                       │                    ▲ pressA/B/C/D()        │ LED colour (every 50 ms)
                       │                    │ transcripts           ▼                        │
                       │  node_helper.js (Node side): starts the 3 Python helpers and       │
                       │  passes JSON lines between them and the sketch                     │
                       └─────────▲────────────────────▲──────────────────────┬─────────────┘
                                 │                    │                      │
 USB webcam ──► gesture_listener.py         voice_listener.py ◄── webcam mic │ {"cmd":"led",...}
                (MediaPipe hands,           (sherpa-onnx streaming            ▼
                 Lab 5 venv)                 Zipformer, Lab 3 venv)    mirror_hw.py ──► GPIO2 ──► WS2812 LED strip
                                                                       (gpiozero + Pi 5     (300 LEDs, 5 V 5 A supply)
 Push buttons ──► GPIO17 / GPIO27 ──────────────────────────────────►   NeoPixel driver)
                                                                       screen_brightness.py ──► monitor brightness (DDC/CI)
```

**Messages (JSON lines over stdin/stdout)**

| From → To | Message |
| :--- | :--- |
| Python → mirror | `{"type":"button","button":"A"}` |
| Python → mirror | `{"type":"transcript","text":"I am loved"}` |
| Python → mirror | `{"type":"status","message":"..."}` |
| Mirror → `mirror_hw.py` | `{"cmd":"led","color":[255,50,150],"brightness":0.8,"fill":0.4,"from":"both"}` |
| Mirror → `voice_listener.py` | `{"cmd":"listen","on":true}` (the mic only listens while an affirmation is on screen) |

**Where computation happens, and why.** Everything runs on the Pi. The sketch decides *what counts*: for example, the list of accepted words for each affirmation is in `sketch.js`. The Python helpers only report what they see and hear. This kept the visuals and the hardware separate, so the team could keep changing the experience in the p5 web editor and pull it onto the Pi with one script (`update-sketch.sh`) without touching the hardware code. The visualizer stays as it is in the p5 editor: `mirror-bridge.js` loads before it and puts the Pi's offline speech recognizer in place of the browser's.

#### Code

All of the code is in [`MagicMirror/`](https://github.com/9JAyemi/Interactive-Lab-Hub/tree/Fall2026/FinalProject/MagicMirror).

| File | What it does |
| :--- | :--- |
| [`config/config.js`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/config/config.js) | Loads MMM-LilyMirror full screen and sets the pins, LED count, brightness, microphone, and Python environments |
| [`MMM-LilyMirror.js`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/MMM-LilyMirror.js) | Shows the sketch in a full-screen iframe, sends buttons, gestures, and transcripts to it, and reads `getLedState()` every 50 ms |
| [`node_helper.js`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/node_helper.js) | Starts the Python helpers, passes JSON lines back and forth, restarts a helper if it crashes (up to 5 times), and sets the monitor brightness at start-up |
| [`sketch/sketch.js`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/sketch/sketch.js) | The p5.js visualizer: water, lilies, text, the Idle → Menu → Confident/Calm/Stretch flow, LED colours, and music. Every setting is in `CONFIG` at the top |
| [`sketch/mirror-bridge.js`]((https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/sketch/mirror-bridge.js)) | Stands in for the browser's `SpeechRecognition` (which needs Google's cloud and doesn't work in Electron) and passes on transcripts from the Pi's offline recognizer, so `sketch.js` runs unchanged |
| [`hardware/gesture_listener.py`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/hardware/gesture_listener.py) | Turns MediaPipe hand landmarks into thumbs up / down / open palm / fist. A gesture has to be held for 0.5 s, followed by a 1.5 s cooldown |
| [`hardware/voice_listener.py`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/hardware/voice_listener.py) | Offline speech. Default: a sherpa-onnx streaming Zipformer that reacts about 0.3 s after the last word. Alternative: Silero VAD + faster-whisper `tiny.en` (about 1.4 s) |
| [`hardware/mirror_hw.py`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/hardware/mirror_hw.py)| GPIO buttons (gpiozero) and the LED strip (Pi 5 NeoPixel driver, or `pi5neo` over SPI) |
| [`hardware/screen_brightness.py`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/hardware/screen_brightness.py) | Turns the monitor's own brightness up to the maximum over HDMI (DDC/CI), so the picture shows through the acrylic |
| [`hardware/led_test.py`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/hardware/led_test.py), [`led_count.py`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/hardware/led_count.py)| Test the LED strip and count its LEDs |
| [`hardware/get_models.sh`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/hardware/get_models.sh) | Downloads the streaming speech model (not stored in git) |
| [`update-sketch.sh`](https://github.com/9JAyemi/Interactive-Lab-Hub/blob/Fall2026/FinalProject/MagicMirror/modules/MMM-LilyMirror/update-sketch.sh) | Pulls the latest `sketch.js` from the team's p5 web editor sketch |

**Gesture detection.** MediaPipe returns 21 landmarks for each hand.
- *Thumbs up/down:* the four fingers must be curled (each fingertip closer to the wrist than its middle joint), and the thumb must be stretched out and point mostly straight up or down, past every other landmark.
- *Open palm:* all four fingers are straight and pointing up, with the thumb out to the side.
- *Fist:* every finger is curled and the thumb is tucked against them.

```python
# hardware/gesture_listener.py
vertical = dy / (math.hypot(dx, dy) + 1e-6)          # thumb direction, -1 = straight up
if vertical < -0.7 and lm[tip][1] < min(others) - margin:
    return "up"
if vertical > 0.7 and lm[tip][1] > max(others) + margin:
    return "down"
```

**Voice.** The microphone only listens while an affirmation is on screen. Partial transcripts are sent while the person is still speaking, and the sketch checks them against that affirmation's `accept` list. For "I am loved", hearing `loved`, `love`, or `loves` counts.

```js
// sketch/sketch.js
{ text: 'I am loved',       accept: ['loved', 'love', 'loves'] },
{ text: 'I am successful',  accept: ['successful', 'success', 'successfully'] },
```

**LEDs.** The sketch's `getLedState()` returns a colour, a brightness, and, during countdowns, a `fill` value (how much of the strip is lit). MMM-LilyMirror reads it every 50 ms and sends it to `mirror_hw.py` only when it changes.

| State | LED behaviour |
| :--- | :--- |
| Idle / menu | Slow fade through blue → white → pink → purple |
| Confident | Pink, moving to gold as affirmations are completed. Blinks 3 times after each one |
| Calm | Periwinkle, dimming after each breathing round. The strip fills up both sides of the frame during each phase |
| Stretch | Soft periwinkle that brightens as you go. The strip fills up during each 30 s hold |

#### Wiring

| From | To |
| :--- | :--- |
| Button A | GPIO17 (physical pin 11) and GND |
| Button B | GPIO27 (physical pin 13) and GND |
| LED strip DIN | GPIO2 (physical pin 3) |
| LED strip 5 V / GND | 5 V 5 A supply |
| Supply GND | Pi GND (shared ground) |
| Monitor | Pi micro-HDMI |
| Webcam (camera + mic) | Pi USB |

LED brightness is capped at `0.175` in `config.js`. A full 300-LED strip at full white would draw far more than the 5 A supply can give. About 0.35 is the safe maximum for that supply, and we use half of it.

#### 4. Creating the Mirror Frame

As we were unable to find a frame without a glass pane that would hold the monitor as well as the mirror adequately, we decided to build the frame of the mirror. Our first step was to identify the different pieces we needed. To do that, we made a blueprint of how we wanted the frame to look like along with the dimensions of different pieces we needed.

<p align="center">
  <img width="600" alt="Screenshot" src="https://github.com/user-attachments/assets/8cbe1e16-1a06-487f-a385-5a848f75cbd4" />
</p>

This image demonstrated how we wanted the mirror to be built. Our goal was to make the mirror resemble a vanity mirror and also be able to hide the monitor. In order to build the frame, we decided to use plywood and screws to hold different parts of the frame together.

<p align="center">
  <img width="600" alt="Screenshot" src="https://github.com/user-attachments/assets/bd570db9-899d-4744-9195-4fd04c1be6de" />
</p>

To create the frame, we measured the monitor and the mirror which helped us determine the different pieces of wood we needed as shown above in the picture. This included pieces to create the edges of the mirror, hide the monitor, and hold the monitor in place.

For the edges of the mirror, we cut the plywood into four skinny trapezoids so they would fit and not overlap when we assembled the frame. The dimensions were:

- 20 x 2 inches for the height
- 26 x 2 inches for the width

To build the part that would hide the monitor, we cut the wood into four rectangles that had dimensions of:

- 19 x 2.5 inches for the height
- 24 x 2.5 inches for the width

Lastly, we cut three pieces of plywood to help hold the monitor in place behind the mirror. Their dimensions were 19 x 1 inches.

Once we cut all these pieces of wood we started to put the frame together.

<p align="center">
  <img width="400" alt="IMG_1127" src="https://github.com/user-attachments/assets/fec7644f-071d-494d-a21a-33a55788213f" />
</p>

<p align="center">
  <img width="400" alt="IMG_8160" src="https://github.com/user-attachments/assets/0a963a9d-0e49-4796-a577-21cb482e7f9c" />
</p>

Since the three pieces we cut to hold the monitor ended up being too long, we found a metal piece which allowed us to attach the monitor to one of the three pieces which we attached to the frame.

<p align="center">
  <img width="600" alt="Screenshot 2026-12-13 at 8 38 18 PM" src="https://github.com/user-attachments/assets/d781d251-befc-4143-b861-2919b0c8f699" />
</p>

Once we built the frame, this is what the mirror looked like.

<p align="center">
  <img width="400" alt="IMG_4069" src="https://github.com/user-attachments/assets/484b5d5e-8eb3-4e24-940f-46d13ffefbc4" />
</p>

As a final touch, we also added LEDs. As stated above, the LEDs helped communicate to the user that the system received the user’s input. It also provided additional cues such as a progress bar for the stretching and guided breathing countdown.

<p align="center">
  <img width="400" alt="IMG_4090" src="https://github.com/user-attachments/assets/39f64b71-92d2-4fb3-b8cf-dbe55e0e0d3e" />
</p>

After putting everything together including the pi and visualizer, this was what the final product looked like.

<p align="center">
  <img width="400" alt="IMG_4093" src="https://github.com/user-attachments/assets/2a3d10ae-2439-4e2e-a02d-d48d46b64ef2" />
</p>

## User Testing 

After we assembled the pieces together, we tested our product with a couple of users.

[User #1](https://drive.google.com/file/d/12p6MaCDoSMPUrOXalfSlAalGPS0umxdn/view?usp=sharing)

[User #2](https://drive.google.com/file/d/1AYczA7OdLwkQrV-idi44fJ9jzlgZ5I7E/view?usp=sharing)

[User #3](https://drive.google.com/drive/u/1/folders/1SEagicwPIRUX_nD0GHPg3xZEtwYYLoWU)

## Personal Reflection

For our this project, somethings I wish we understood better was the complexity of each task. For instance, I expected the technical side to be the hardest as it combined multiple concepts that we learned throughout the course, however building the frame ended up being the most time-consuming and complex task. It took around 45 minutes to just think through the pieces we needed and how we planned to build the frame and then the whole day to put the frame together. Another aspect that I'd wish we knew at the start of the project was the type of display and the color format we needed to make the display appear through the mirror in a well-lit room. Lastly, we also learned how costly it can be to create a smart mirror. This is because initially we wanted to make the mirror touchscreen, however the mirror and infrared screen (the element that would make it a touchscreen) itself would cost around $300. Overall, through this project, we learned how creating physical digital products can get complex for companies when trying to balance the physical build, technical components, and resource constraints.

#### Resources 

[Instructions on How to Create the Mirror](https://www.instructables.com/How-to-Build-a-Raspberry-Pi-Smart-Mirror/) 

Claude to create the code for the p5.js visualizer
