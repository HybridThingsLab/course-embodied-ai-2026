# Animate

Module 2: movements over time. Play clips such as yes, no and maybe, and make your own.
Give a clip a sound, or play sounds on their own.

Before: [Puppet](1-puppet.md). Next: [Sense](3-sense.md).

## Clips: 02_animate.toe

A **clip** is a movement over time: one channel per robot control, many samples. Open
[`touchdesigner/02_animate.toe`](../touchdesigner/02_animate.toe) and start
`reachy_hub` as in Puppet. Then click `library`, choose a **Clip** on its Clip page and
press **Play**.

| Operator | What it does |
| --- | --- |
| `library` (a `clip_player`) | plays a clip from [`touchdesigner/clips`](../touchdesigner/clips/README.md): yes, no, maybe, look_around, cheerful1, and the ones you make |
| `recorder` | makes a clip from the pose the robot reports; its Teach page makes the real robot soft |
| `clips` (Math: Combine CHOPs *Add*) | what `library` plays, added to all nine channels at 0 |
| `pose` (Constant) → `smooth` (Lag) → `reachy_mapping` | a pose typed in, for the simulator: each part from 0 to 1, 0.5 the middle, into how far it goes ([Puppet](1-puppet.md#the-reachy_mapping-component)) |
| `switch` (Switch) | what the robot follows: Index 0 = `pose`, 1 = `clips` |
| `teach` (Constant) | the channel `reachy/teach`; its value is `recorder`'s Teach, `op('recorder/out2')['teach']` |
| `to_robot` (Merge) → `reachy_hub` → `robot_pose` (Null) | `switch` and `teach` together, out to the robot, and its measured pose back, into `recorder` |
| `reachy_model` → `display` (Null TOP) | the robot as a 3D model: the pose the simulator or the robot reports, behind the network |

**Make a clip of your own, pose by pose:**

- **On the robot:** click `recorder` and switch **Teach** on, on its Teach page: the
  motors go soft. Move the head and antennas by hand, gently, holding the head shell,
  and press **Add Key** on its Record page. Next pose, Add Key again. Switch Teach off
  when you are done. Never move the robot by hand while Teach is off: the motors hold
  against you.
- **In the simulator:** set the Index of `switch` to 0, type a pose into `pose` (each part
  from 0 to 1) and press **Add Key**. Next pose, Add Key again. Set the Index back to 1
  when you are done.

Then give it a **Name** on `recorder` and press **Save**: it becomes a clip file, in the
Clip menu of `library` and of every other `clip_player`. Choose it there and press
**Play**. Saved again under the same name, press **Reload** on `library`. The `readme`
in the project has the steps.

While you teach, hold the head up a little: with the motors soft it sinks, and the clip
plays back no lower than the robot's range.

## Playing a clip: the clip_player component

[`clip_player.tox`](../touchdesigner/components/clip_player.tox) plays a clip from its
start to its end.

- **Clip** lists the files in [`touchdesigner/clips`](../touchdesigner/clips/README.md).
  If your `.toe` is saved outside the project folder, set **Clips Folder**.
- **Play**, **Stop**, **Loop**, **Speed** (2 = twice as fast), and **Fade**: the
  seconds over which a clip fades in and out, so it never jumps. At another Speed,
  **Status** says how long the clip plays; **Clip Length** stays its own length.
- **Input 1** (optional): a clip as a CHOP, such as `recorder`'s output. It plays
  instead of the file.
- **Input 2** (optional): a trigger. The clip plays when it goes from 0 to 1: a button,
  a gesture, a sound.
- **Output 1:** the clip's channels, 0 while nothing plays. Add it to what else moves
  the robot, channel by channel (a Math CHOP, *Add*, as `clips` does), and the clip plays
  on top.
- **Output 2:** `running`, `done` and `timer_fraction` (0 to 1 while it plays), for
  example to start something when a clip ends.
- **Sound**, on its Sound page: a sound from
  [`touchdesigner/sounds`](../touchdesigner/sounds/README.md) that starts with the clip.
  It plays to its own end, also when the clip is shorter; **Stop** stops both. With
  **Loop** on it starts again with the clip once it has ended. Also on that page:
  - **Play Sound**: the sound alone, to hear it.
  - **Delay**: seconds from the start of the clip to the start of the sound.
  - **Ends With the Clip**: the sound stops when the clip ends.
  - **Sound Speed**: 2 plays it twice as fast and higher, 0.5 slower and lower.
  - **Volume**, and **Output**: where it plays, one of this computer's sound outputs.

For several clips at once, use one player per clip; for clips one after the other, a
`clip_sequence`. It works with any channels, not only the robot's.

## Clips one after another: the clip_sequence component

[`clip_sequence.tox`](../touchdesigner/components/clip_sequence.tox) plays up to ten
clips one after the other, with a pause after each if you like. In `02_animate.toe`,
drag it into the network and wire its first output into `clips`, below `library`.

On its **Sequence** page:

- **Clip 1** to **Clip 10** list the files in
  [`touchdesigner/clips`](../touchdesigner/clips/README.md), as on a `clip_player`. An
  empty one is left out.
- **Pause 1** to **Pause 10**: seconds to wait after that clip. Output 1 goes back to 0
  meanwhile, so the robot rests. The pause after the last clip comes, with **Loop** on,
  before Clip 1 plays again.

On its **Play** page:

- **Play** starts from Clip 1, **Stop** also ends a pause. **Status** says which clip or
  pause it is at.
- **Loop**, and **Speed**: the clips' speed; the pauses stay in seconds.
- **Fade**: where one clip follows another without a pause, the first fades out while
  the next fades in, over this many seconds, so one movement flows into the next. At 0
  the next clip starts at once.

On its **Sound** page:

- **Sound 1** to **Sound 10**: a sound for each clip, from
  [`touchdesigner/sounds`](../touchdesigner/sounds/README.md). It starts with its clip
  and plays to its own end.
- **Delay 1** to **Delay 10**: seconds from the start of the clip to the start of its
  sound.
- **Volume** and **Output** are for all of them.

Its input and outputs:

- **Input 1** (optional): a trigger. It starts from Clip 1 when it goes from 0 to 1.
- **Output 1:** the clips' channels, 0 while nothing plays, as a `clip_player`'s.
- **Output 2:** `done`, `running` and `step` (1 to 10). Wire it into the input of a
  second `clip_sequence`: that one starts when this one is done.

Set everything on its own pages: the `clip_player`s inside follow them.

## Playing a sound: the audio_player component

[`audio_player.tox`](../touchdesigner/components/audio_player.tox) plays a sound file:
once, in a loop, faster or slower.

- **Sound** lists the files in [`touchdesigner/sounds`](../touchdesigner/sounds/README.md):
  Pollen's sounds for the robot's emotions, and your own (`.wav`, `.mp3`, `.aif` or
  `.aiff`). If your `.toe` is saved outside the project folder, set **Sounds Folder**.
- **Play**, **Stop**, **Loop**, **Speed** (2 = twice as fast, and higher), and **Fade**:
  the seconds over which it fades out after Stop. **Volume**, and **Output**: where it
  plays, one of this computer's sound outputs.
- **Input 1** (optional): a trigger. The sound plays when it goes from 0 to 1.
- **Output 1:** `level`, how loud the sound is now, from 0 to 1. Rename it to a robot
  channel and put it into `reachy_mapping`, and a part moves with the sound. Volume does
  not change it.
- **Output 2:** `running`, `done` and `timer_fraction`, as on a `clip_player`.

## Making a clip: the recorder component

[`recorder.tox`](../touchdesigner/components/recorder.tox) makes a clip from what
arrives on its input: the robot's pose, a slider, a face. Its output is the clip so
far: wire it into a `clip_player` to play it.

- **Add Key** adds the input as it is now as the next pose. **Remove Last Key** and
  **Clear** undo. **Seconds per Key** is the time from one pose to the next.
- **Record** on, move, **Record** off: a take, one pose per frame. It replaces the keys.
- **Teach**, on the Teach page: output 2, `teach`, is 1 while it is on. Given to the
  robot as `reachy/teach` (in `02_animate.toe`, a Constant whose value refers to it),
  it makes the motors soft, to move the robot by hand. **Teach While Recording** (on) makes `teach` 1 while a take
  is recorded as well. Switch it off for a take in the simulator: in teach mode the
  robot follows nothing.
- **Easing** (*Smooth* or *Linear*) is how it moves between keys. **Stretch** makes the
  clip longer (2) or shorter (0.5).
- **Save** writes the clip as **Name** into the clips folder. It is then in the Clip
  menu of every `clip_player`.
