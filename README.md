winter term 2026/2027<br>
Technical University of Applied Sciences Augsburg, Prof. Andreas Muxel & Mathias Hradecsni<br>
[Hybrid Things Lab](https://github.com/HybridThingsLab), Faculty of Design

# Physical Interfaces / Embodied Interaction with AI

## Sense · Think · Move

Give a thing a behaviour in [TouchDesigner](https://derivative.ca/): what it does when
nothing happens, how it reacts to a face or a voice, and how it answers what is said to
it. The body to begin with is the
[Reachy Mini](https://www.pollen-robotics.com/reachy-mini/) robot: a head that turns,
tilts and shifts, two antennas and a turning base.

**No robot needed:** everything runs with a simulated robot on macOS and Windows, and
the same files drive the real one.

## Start here

1. Install TouchDesigner, get this repository and run its setup:
   [docs/getting-started.md](docs/getting-started.md).
2. Open `touchdesigner/01_puppet.toe`, click `reachy_hub`, press **Start** on its
   Station page and wait for `ready`: `reachy_model` shows the simulated robot. Drag
   the value of `head_yaw`, and the robot turns.

## The modules

Each module has a project to open, in [`touchdesigner/`](touchdesigner/), and a guide.

| | Module | What it is about | Open |
| - | ------ | ---------------- | ---- |
| 1 | [Puppet](docs/1-puppet.md) | Move the robot directly, part by part, from 0 to 1. | `01_puppet.toe` |
| 2 | [Animate](docs/2-animate.md) | Movements over time: play clips such as yes and no, with sounds, and make your own. | `02_animate.toe` |
| 3 | [Sense](docs/3-sense.md) | A face, a hand, a voice and a spoken sentence, as numbers to react to. | `03_sense.toe` |
| 4 | [Think](docs/4-think.md) | Speech to text, a model that chooses one of your options, a voice, and a model that answers, each in a base of its own. | `04_think.toe` |
| 5 | [Compose](docs/5-compose.md) | All of it as one behaviour: it sleeps, wakes, looks, listens and answers, each a layer in a mixer. | `05_compose.toe` |
| 6 | [A Microduck, without a duck](docs/6-duck.md) | The same behaviour, another body: a small duck that walks and does a forward roll, as a 3D model. | any of them, with `duck_hub` and `duck_model` |

The idea behind all of them: a **signal** such as `face/x`, `voice/level` or `brain/yes`
says what happens and trigger movements. The robot takes channels named after its
controls, such as `reachy/head/yaw`, through `reachy_hub`. In between is the
**behaviour**: a network of ordinary TouchDesigner operators that you build.

## The components

Drag a `.tox` from [`touchdesigner/components/`](touchdesigner/components/) into your
network.

| Component | What it does |
| --------- | ------------ |
| [`reachy_hub`](docs/1-puppet.md#the-reachy_hub-component) | The robot: channels in, its pose out, and Start / Stop for the robot software. |
| [`reachy_model`](docs/1-puppet.md#without-a-robot-the-reachy_model-component) | The robot as a 3D model. Needs no robot and no setup. |
| [`reachy_mapping`](docs/1-puppet.md#the-reachy_mapping-component) | A value from 0 to 1, named like a robot channel, into how far that part goes: an in (0 and 1 to start) and an out for each part, on its Mapping page. Everything in `01_puppet.toe` goes through it, right before the hub; in the starters after it the typed pose, the face, the voice and the thinking tilt do, and so does a value of your own. |
| [`clip_player`](docs/2-animate.md#playing-a-clip-the-clip_player-component) | Plays a clip, and a sound with it if you choose one. |
| [`clip_sequence`](docs/2-animate.md#clips-one-after-another-the-clip_sequence-component) | Plays up to ten clips one after the other, with a pause after each. |
| [`audio_player`](docs/2-animate.md#playing-a-sound-the-audio_player-component) | Plays a sound, and says how loud it is. |
| [`recorder`](docs/2-animate.md#making-a-clip-the-recorder-component) | Makes a clip. |
| [`face_signal`](docs/3-sense.md#a-face-the-face_signal-component) | A face in front of the camera. |
| [`hand_signal`](docs/3-sense.md#a-hand-the-hand_signal-component) | A hand in front of the camera. |
| [`voice_signal`](docs/3-sense.md#a-voice-the-voice_signal-component) | How loud it is, and whether someone speaks. |
| [`speech_signal`](docs/3-sense.md#what-was-said-the-speech_signal-component) | What was said, as a sentence. |
| [`brain_signal`](docs/4-think.md#a-decision-the-brain_signal-component) | A sentence in, a model's choice among your options out. |
| [`answer`](docs/4-think.md#an-answer-the-answer-component) | A sentence in, a language model's short spoken answer out, for a speaker to say. |
| [`speaker`](docs/4-think.md#a-voice-the-speaker-component) | A voice: a sentence in, spoken by Kokoro, Edge's voices, Supertonic or Piper, and how loud it is. |
| [`mixer`](docs/5-compose.md#mixing-layers-the-mixer-component) | Mixes layers of channels by name: each adds to or takes over what is below it, by its weight. |
| [`duck_hub`](docs/6-duck.md#the-duck_hub-component) | A demo: the same channels, as what Pollen's Microduck would be asked, walking and gestures included, for `duck_model`. It drives no duck yet. |
| [`duck_model`](docs/6-duck.md#the-duck_model-component) | The Microduck as a 3D model, doing what `duck_hub` asks as it did in Pollen's simulator: walking, rolling, kicking, sitting, falling over. No duck needed. Its shapes are Pollen's, [CC BY-NC-SA 4.0](touchdesigner/components/duck_model_LICENSE.md). |

## Also in the guides

- [robot-channels.md](docs/robot-channels.md): every channel the robot takes and its
  range, and how to send them without `reachy_hub`.
- [simulator-and-robot.md](docs/simulator-and-robot.md): the real robot, teach mode,
  and what to do when something goes wrong.
