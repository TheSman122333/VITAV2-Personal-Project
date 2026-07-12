# VITA - An Ambient AI Care Companion Robot

![VITA](vita_head.jpg)

VITA is a bedside robot for hospital rooms. It listens, watches, monitors vitals, and writes clinical documentation, and it does all of it locally. There's an ambient AI medical scribe, a computer vision patient safety monitor, a wireless vitals wearable, and a general smart companion, all running on one PC in the room. No patient audio, video, vitals, or notes ever leave the local network. Nothing touches the cloud.

---

## Table of Contents

- [VITA - An Ambient AI Care Companion Robot](#vita---an-ambient-ai-care-companion-robot)
  - [Table of Contents](#table-of-contents)
  - [What was given vs. what I built](#what-was-given-vs-what-i-built)
  - [What VITA does](#what-vita-does)
  - [System architecture](#system-architecture)
  - [The five subsystems](#the-five-subsystems)
    - [1. Ambient AI medical scribe into OpenEMR](#1-ambient-ai-medical-scribe-into-openemr)
    - [2. Computer vision patient safety monitor](#2-computer-vision-patient-safety-monitor)
    - [3. Wearable vitals + early warning score](#3-wearable-vitals--early-warning-score)
    - [4. Smart companion and room control](#4-smart-companion-and-room-control)
    - [5. Home Assistant nursing station](#5-home-assistant-nursing-station)
  - [Hardware (full parts list)](#hardware-full-parts-list)
  - [Software stack](#software-stack)
  - [Problems I actually had to solve](#problems-i-actually-had-to-solve)
  - [Safety and privacy decisions](#safety-and-privacy-decisions)
  - [Credits](#credits)
  - [Images](#images)

---

## What was given vs. what I built

VITA's face is an InMoov head, the open source 3D printed robot designed by Gaël Langevin, and it runs on his MyRobotLab framework. I want to credit that clearly and up front because it deserves it.

That said, I think it's important to be honest about what that starting point actually is. Out of the box, InMoov plus MyRobotLab gets you an animatronic head that can move its jaw and hold a pretty bad, but generic chatbot conversation. It has no concept of a patient, a nurse, a medical record, a vital sign, a bed, a fall, a medication, or a clinical note. Everything VITA actually does as a care robot is work I did for this project.

Here's the breakdown:

| Capability | Origin |
|---|---|
| Ambient AI medical scribe (voice toggled, LLM generated SOAP notes) | Built by me from scratch |
| Pushing clinical notes into OpenEMR as real chart encounters | Built by me from scratch |
| CV bed exit / fall / seizure monitoring and escalation logic | Built by me from scratch (the segmentation model is off the shelf, but every line interpreting its output is mine) |
| Wireless vitals wearable (hardware assembly plus the full backend) | Built by me from scratch |
| Deterministic NEWS2 early warning scoring and alerting | Built by me from scratch |
| MQTT alert system feeding a Home Assistant nursing dashboard | Built by me from scratch |
| Medication reminders, nurse call, voice room control | Built by me from scratch |
| Custom Piper voice model (trained and self hosted) | Made by me |
| All the LLM prompt engineering (clinical JSON SOAP output, vitals narratives) | Written by me |
| Chatbot healthcare intents (AIML) | My additions on top of the stock chatbot base |
| MyRobotLab speech/chat pipeline behavior | Heavily modified by me |
| OpenEMR's app registration page | Patched by me (real upstream bug) |
| InMoov head design, MRL runtime, segmentation model, TTS engine, LLM weights | Open source components, credited below |

So the honest summary is: the open source world contributed a plastic head and a set of engines. The actual product, an integrated care robot, was designed, built, wired together, debugged, and hardened by me for this hackathon.

---

## What VITA does

Hospitals are short staffed. Nurses spend hours on documentation instead of care, patients fall out of bed unnoticed, and deteriorating vitals get caught late. VITA goes after all three problems at once:

- Say "toggle scribe mode" and VITA goes silent, ambiently listens to the clinician and patient talk, and when the visit ends it generates a structured SOAP note with a local LLM and pushes it straight into OpenEMR as a real encounter in the patient's chart. The clinician never touches a keyboard.
- VITA's eye camera watches the bed. If the patient tries to get up, falls, or shows seizure-like motion, VITA speaks up ("let me call the nurse for help") and pages the nursing station through Home Assistant at the same time.
- A wrist wearable streams vitals wirelessly. VITA computes a clinical early warning score (NEWS2) with plain deterministic rules, and if heart rate or oxygen saturation crosses clinical thresholds, it interrupts whatever it's saying, announces the abnormal vitals out loud, and alerts the nurse.
- Between emergencies, VITA is just a companion. It chats with a custom personality and voice, reminds the patient which medications to take and when, controls the room lights by voice, and calls the nurse on request.

---

## System architecture


```
                              ┌─────────────────────────────┐
                              │      HOST PC (Windows 11)    │
                              │                              │
  ┌──────────────┐  wireless  │  ┌────────────────────────┐  │
  │ Wearable      │  vitals    │  │ MyRobotLab (heavily     │  │
  │ ESP32 +       ├───────────►│  │ customized) - speech,   │  │
  │ MAX30102      │  gateway   │  │ chatbot, servo control  │  │
  └──────────────┘  ESP32/USB  │  └───────────┬────────────┘  │
                              │              │                │
  ┌──────────────┐            │  ┌───────────▼────────────┐  │
  │ InMoov head   │◄──────────┤  │ MY CUSTOM SERVICES:     │  │        ┌──────────────┐
  │ (eye camera,  │  Arduino  │  │ • AI scribe pipeline    │  │  MQTT  │ Home Assistant│
  │ jaw servo,    │  Nano     │  │ • CV safety monitor     │  ├───────►│ (VirtualBox)  │
  │ speaker, mic) │           │  │ • Vitals/NEWS2 backend  │  │        │ nurse alerts, │
  └──────────────┘            │  │ • Alert escalation      │  │        │ room controls │
                              │  └───────────┬────────────┘  │        └──────────────┘
                              │              │                │
                              │  ┌───────────▼────────────┐  │
                              │  │ Local AI: Llama 3       │  │
                              │  │ (Ollama), Piper TTS     │  │
                              │  │ (my custom voice),      │  │
                              │  │ PP-HumanSeg (OpenCV)    │  │
                              │  └───────────┬────────────┘  │
                              │              │                │
                              │  ┌───────────▼────────────┐  │
                              │  │ OpenEMR 8.0 (XAMPP)     │  │
                              │  │ encounters + SOAP notes │  │
                              │  └────────────────────────┘  │
                              └─────────────────────────────┘
```

Everything inside the box runs on one machine in the patient's room. The only network traffic is MQTT to the local Home Assistant instance. Nothing touches the internet.

---

## The five subsystems

### 1. Ambient AI medical scribe into OpenEMR

This is the flagship feature and honestly the hardest engineering in the project. A clinician says the wake phrase and VITA switches into scribe mode: its chatbot personality gets fully muted so it never butts into the consultation, but it keeps listening to everything said in the room. When the clinician ends the session by voice, the whole conversation goes to a locally running Llama 3 model, which writes up a structured SOAP note (Subjective, Objective, Assessment, Plan, plus chief complaint and key symptoms).

And the note doesn't just sit in a text file. It gets pushed into OpenEMR as a real clinical encounter through OpenEMR's authenticated OAuth2 REST API, and shows up in the patient's chart exactly like a human scribe entered it. If OpenEMR is down or unreachable, the note gets queued locally so nothing is lost.

![A VITA-generated SOAP note in OpenEMR](openemr_soap.png)

None of this existed anywhere in the InMoov/MyRobotLab world, so I had to figure most of it out the hard way:

- Muting a chatbot without deafening the robot. The robot has to keep hearing (to transcribe, and to hear the stop command) while its conversational brain is fully suppressed, and then recover cleanly afterwards.
- A voice exit that works while the voice pipeline is suppressed. The command to leave scribe mode has to travel a path that scribe mode itself doesn't block, so I built an out of band control channel where my scribe service commands the robot directly.
- Real world speech recognizer behavior: double fired recognitions, stale phrases, and chatbot state that silently persists across robot restarts (a genuinely nasty failure mode I had to diagnose and design around).
- A two pass LLM strategy where a second, targeted pass fills in any SOAP fields the first pass left empty using the context that's already established, so notes come out complete instead of half blank.

### 2. Computer vision patient safety monitor

Using the camera in InMoov's eye, VITA runs a human segmentation neural network (PP-HumanSeg) on the live video feed. All the model gives you is a body silhouette. Everything that turns that silhouette into safety decisions is mine:

- Bed exit detection: I define a virtual bed zone in the frame, and if the patient's body leaves it, the alert logic starts counting.
- Fall detection: sudden erratic change in the body's proportions over a sliding window.
- Seizure motion detection: sustained abnormal motion energy in the segmentation mask over a longer window.
- False positive suppression: mask smoothing across frames, morphological cleanup, minimum size filtering, and a temporal confirmation window. A raised arm or a passing visitor does not trigger an alarm, the condition has to persist before VITA acts.
- Tiered alerting: the first confirmed detection notifies the nursing station through Home Assistant and makes the robot speak. While the condition persists, VITA keeps re-warning the patient by voice on a cooldown instead of re-paging the nurse over and over.


### 3. Wearable vitals + early warning score

A two node wearable I put together: an ESP32 with a MAX30102 pulse oximeter on the patient's wrist streams heart rate and SpO₂ wirelessly to a gateway ESP32 plugged into the host PC. My backend computes a partial NEWS2 score (the standard UK clinical early warning score) using purely deterministic thresholds.

One design decision I care about here: the LLM is never in the alerting path. The decision to alert is 100% rule based clinical thresholds. The LLM only produces an optional plain language narrative of the vitals trend. Readings are median smoothed, have to stay abnormal for several consecutive readings, and alerts are cooldown limited, so sensor noise can't page a nurse. When an alert does fire, VITA interrupts its own speech mid sentence to announce the abnormal vitals, and Home Assistant notifies staff.

### 4. Smart companion and room control

- Custom personality and voice. VITA speaks with a Piper text to speech voice model I trained myself and self host in Docker, with the jaw servo synced to speech.
- Medication reminders, time aware by voice. Ask "what pills do I have to take" and VITA answers based on the current time against the patient's schedule, or proactively reminds at dose times.
- Nurse call. Saying "notify the nurse" publishes a request to the nursing dashboard instantly.
- Room control. Lights on and off by voice through Home Assistant.
- General chat, with my custom healthcare intents layered onto the chatbot engine.

### 5. Home Assistant nursing station

A Home Assistant instance (running in VirtualBox) acts as the nursing station hub. All robot alerts (bed exit, fall, seizure, abnormal vitals, nurse call) arrive over the MQTT setup I designed and show up on a dashboard, where they can drive whatever downstream automation you want: pagers, lights, notifications to staff phones.


---

## Hardware (full parts list)

| Part | Role |
|---|---|
| InMoov head (3D printed, open source design by Gaël Langevin) | The robot's face. Houses the eye camera, jaw mechanism, and speaker |
| Eye camera (InMoov's built in eye cam) | Video feed for the patient safety CV monitor |
| Jaw servo | Mouth movement synced to speech |
| Arduino Nano | Servo control for the InMoov head |
| 2x ESP32 dev boards | One on the wearable, one as the USB gateway receiving vitals wirelessly |
| MAX30102 pulse oximeter module | Heart rate + SpO₂ sensing on the wearable |
| Microphone | Speech recognition input (chat + ambient scribe) |
| Speaker | VITA's voice output |
| Host PC: Intel i9-12900K, AMD RX 6700 XT, Windows 11 | Runs the entire local stack: LLM, TTS, vision, MRL, OpenEMR, and all my custom services |

No cloud services, no external APIs. This parts list plus a mid range PC is the whole system.

---

## Software stack

| Layer | Technology |
|---|---|
| Robot framework | MyRobotLab (heavily customized by me, see the breakdown above) |
| Chatbot engine | ProgramAB (AIML) with my custom healthcare intents |
| Large language model | Llama 3 running fully locally via Ollama |
| Text to speech | Piper, with a custom voice model I trained, self hosted in Docker |
| Computer vision | OpenCV DNN + PP-HumanSeg segmentation, with my heuristic safety layer on top |
| Medical records | OpenEMR 8.0 (XAMPP/MySQL) via OAuth2 REST, integration built by me |
| Smart hospital hub | Home Assistant + MQTT, alert layout designed by me |
| Glue and services | Python (CPython services + Jython inside MRL), Java (MRL runtime) |

---

## Problems I actually had to solve

A few of the things that had to be figured out to make VITA real, none of which shipped with any component I used:

- OpenEMR's own app registration page has a bug that makes it impossible to register the kind of API client VITA needs. I diagnosed it and patched OpenEMR itself.
- OpenEMR's OAuth2 key generation silently fails on Windows/XAMPP because of an OpenSSL misconfiguration buried in how Apache inherits its environment. Took a while to track down. Fixed.
- The chatbot's memory persists across robot restarts in a way that could trap the robot permanently in scribe mode after an unclean shutdown. I redesigned the state handling so every boot starts clean.
- Speech recognizers fire twice. A single spoken command could toggle scribe mode on and instantly back off again. Debounced at the control layer.
- A raised arm looks like a bed exit to a naive bounding box check. The temporal confirmation and smoothing pipeline exists because of exactly this kind of real world testing.

These are the challenges of the project. Not any single component, but making a dozen independent systems behave as one reliable robot.

---

## Safety and privacy decisions

1. Everything is local. Speech recognition, the LLM, TTS, and vision all run on the in-room PC. Patient conversations, video, vitals, and clinical notes never leave the local network.
2. The LLM never makes safety decisions. Vitals alerting is purely deterministic clinical thresholds (NEWS2). Vision alerting is purely deterministic heuristics. The LLM only writes text (notes and narratives), it never triggers anything.
3. Alerts are debounced everywhere. Median smoothing, persistence requirements, temporal confirmation windows, and cooldowns at every layer mean a noisy sensor or a raised arm doesn't cry wolf. When VITA pages a nurse, it means it.
4. Humans stay in the loop. SOAP notes land in OpenEMR for clinician review. VITA documents, it does not diagnose.
5. Designed to be as HIPAA compliant as can be.

---

## Credits

- Gaël Langevin, creator of the InMoov open source 3D printed robot ([inmoov.fr](https://inmoov.fr/)) and founder of the MyRobotLab ecosystem. VITA's face and robot framework exist because of his work, generously shared with the world.
- The MyRobotLab community, for the robot runtime and InMoov service integrations.
- PaddlePaddle, for the PP-HumanSeg human segmentation model.
- OpenCV, the vision runtime.
- Rhasspy / Michael Hansen for the Piper TTS engine (the voice model itself is my own), and artibex for the Piper HTTP Docker image.
- Meta / Ollama, for Llama 3 and the local model runtime.
- The OpenEMR community, for the open source EMR.
- Home Assistant, Eclipse Mosquitto, and Eclipse Paho, for the smart room hub and MQTT stack.

---


## Images

![VITALS SENSOR](PXL_20260712_013202691.jpg)

![FULL BREADBOARD SETUP](PXL_20260712_013151861.jpg)

![My school personal-project presentation](20260506_105806.jpg)

![First time trying it with a wig](20260318_204902.jpg)
