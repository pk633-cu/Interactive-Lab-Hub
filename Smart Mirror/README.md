# Smart Mirror 

**Group Members** - Alina Patel (net ID), Pallavi Srinivas (net ID), Abiola Bolaji (Net ID), Pallavi Khanna (pk633)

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

**3. The Project Timeline?**

_Experience Design/Visuals:_ November 30th

_Hardware:_ December 5th

_Iterative Testing:_ December 5th-10th

**4. Hardware & Materials**

**Mirror and display:**

- **18 × 24-inch two-way mirror acrylic**
- **HDMI monitor** - the 12 × 20-inch one may work; need to confirm its outer dimensions and that it fits behind the arch
- **Micro-HDMI-to-HDMI cable** - connects the Raspberry Pi 5 to the monitor

**Electronics and interaction:**

- **Raspberry Pi 5**
- **MicroSD card, 32 GB or larger**
- **USB-C power supply for the Pi** - Pi’s power separate from its HDMI connection
- **About 2.5 meters of 5V addressable RGB LED strip**, ideally around 30 LEDs per meter, to allow room to route it around the arch

**5. Fallback Plan**

Interactive coffee table with a concrete musical interaction (streaming/music reactive LEDs/music visualizer)

## Design Process 

#### 1. Storyboarding

#### 2. Creating the Visuals

#### 3. Making the Pi interactive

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
