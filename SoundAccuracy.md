# How Cortland's sound was matched to a real Apple IIGS

On 27 December 2026 a real Apple IIGS was recorded and measured, and Cortland was changed to match it. This page explains what was
found, in plain words first and with the exact numbers at the end.

> **So far this is one machine: a ROM 01 IIGS,** recorded from a stereo card (Drew TDX) and from its own headphone socket. A ROM 03 is
> still to be measured.

These changes are in version 0.4.0.

## In short

- The IIGS's sound chip plays up to 32 voices, each with its own volume from 0 to 255. Apple's manual says that number simply multiplies
  the sound. **On the real chip it doesn't: quiet notes are much quieter than the manual says.**
- Cortland followed the manual, so its quiet notes were too loud. It now uses the volumes measured from the real machine.
- Very small waves, one voice controlling another, and the sound of the IIGS's own headphone socket were measured too, and are now in Cortland.
- As a test, the theme of Space Quest III was recorded from both. In its first 80 seconds they are normally within 0.3 dB of each other,
  second by second, on the left and on the right. That is too small a difference to hear.

## How it was measured

1. A small test program on the IIGS plays a fixed list of tones, always with the same timing.
2. The output of a stereo card, or of the IIGS's headphone socket, goes into a USB recording box on a PC.
3. A program on the PC finds each tone in the recording and measures only that tone's pitch, so hum and hiss hardly count.
4. Everything is compared with one voice at full volume in the same recording, so the loudness of the card and the box doesn't matter.
5. The volumes were measured twice, with one voice and with eight together. The two agree within 0.1 dB wherever the recording was clean.
6. Cortland plays the same test and is measured in the same way.

The numbers come from these recordings, not from another emulator.

## What was found, and what Cortland does

### Volume

How loud a voice is, compared with full volume. 6 dB down is half the signal; about 10 dB down *sounds* half as loud.

![Loudness of one voice at each volume: the manual's line falls gently, the real IIGS's falls away steeply below about 64](images/sound-volume.svg)

| Volume | The manual | The real IIGS |
|---:|---:|---:|
| 255 | 0 dB | 0 dB |
| 192 | -2.5 dB | -2.9 dB |
| 128 | -6.0 dB | -7.3 dB |
| 64 | -12.0 dB | -16.1 dB |
| 32 | -18.0 dB | -30.6 dB |
| 24 | -20.5 dB | -42.0 dB |
| 20 | -22.1 dB | -50.9 dB |

You hear it in soft notes and at the end of a fade, which dies away sooner than the manual suggests.

It has long been assumed that the volume is a plain multiplication. Ian Brumby is reported to have measured recently that it is not. We
have not seen those figures, so we can't say how closely they match these, but both say the same thing: it is not linear.

**In Cortland:** the measured volumes are used. "Sound like a real IIGS" in the Sound menu is on to begin with. Off gives the manual's plain volumes,
without the small-wave and headphone-socket effects below.

### One voice handing over to another

Two voices can take turns, so that a sound goes on without a break. On the real chip there is a tiny gap, one sample long, when an
odd-numbered voice hands over to an even one, and none the other way. Apple's Technical Note 11 mentions it too.

**In Cortland:** the same. Version 0.3.0 had a guess at this, and its clicks were too strong.

### Very small waves are quieter still

A sound stored as a very small wave loses more than its size and the volume table say, mostly at low volume. The extra loss:

![Extra loss of very small waves at five volumes: it grows as the wave gets smaller and the volume lower](images/sound-small-waves.svg)

| Wave height (127 is the largest) | Volume 255 | 128 | 64 | 48 | 32 |
|---:|---:|---:|---:|---:|---:|
| 32 | 0.1 dB | 0.1 dB | 0.2 dB | 0.2 dB | 0.7 dB |
| 16 | 0.2 dB | 0.2 dB | 0.4 dB | 0.5 dB | 1.4 dB |
| 8 | 0.4 dB | 0.5 dB | 0.9 dB | 1.3 dB | 4.2 dB |
| 4 | 0.9 dB | 1.3 dB | 2.5 dB | 4.3 dB | too quiet to say |
| 2 | 2.0 dB | 3.2 dB | 8.0 dB | too quiet to say | too quiet to say |
| 1 | 4.1 dB | 7.4 dB | 14 dB | too quiet to say | too quiet to say |

Most music uses larger waves, where the loss is too small to notice.

The reason is that the chip's steps are not all the same size. The one in the middle of the wave is the worst, and a very small wave is made of
little else.

**In Cortland:** the same uneven steps, normally within 0.12 dB of the real machine.

### One voice controlling another's volume (AM)

An odd-numbered voice can be set to control the volume of the voice after it (1 controls 2, 7 controls 8). This is called AM, short for
amplitude modulation. Done slowly, it is a tremolo; done fast, it changes the tone. The controlling voice's own sound isn't heard; instead each
of its bytes becomes the other voice's volume, and follows the same measured volumes as above:

| The controlling voice's byte | The next voice, against full volume |
|---:|---:|
| 255 | 0 dB |
| 224 | -1.3 dB |
| 192 | -2.9 dB |
| 128 | -7.3 dB |
| 64 | -16.3 dB |
| 32 | -31.4 dB |

- The volume settings of both voices are ignored while this goes on.
- It is fast: a control wave of 640 Hz works as well as a slow one.
- If the controlling voice is stopped, the other keeps the last volume it was given.
- An even voice in this mode doesn't control a volume. It restarts the voice after it, which is the chip's "sync".

**In Cortland:** the same, normally within 0.1 dB, for slow and fast control waves.

### The IIGS's own headphone socket

The socket is mono and has its own electronics after the sound chip. A stereo card bypasses them.

**The volume setting** (0 to 15, as in the Control Panel) isn't even either. Each step does more towards the bottom, and 0 is not quite silent:

![Loudness at the headphone socket for the IIGS's volume 0 to 15: small steps at the top, large ones at the bottom](images/sound-headphone-volume.svg)

| Volume | Loudness | Volume | Loudness |
|---:|---:|---:|---:|
| 15 | 0 dB | 7 | -9.6 dB |
| 14 | -0.3 dB | 6 | -12.9 dB |
| 13 | -0.7 dB | 5 | -17.4 dB |
| 12 | -1.3 dB | 4 | -22.3 dB |
| 11 | -2.2 dB | 3 | -28.8 dB |
| 10 | -3.2 dB | 2 | -35.4 dB |
| 9 | -4.9 dB | 1 | -43.3 dB |
| 8 | -6.8 dB | 0 | -51.4 dB |

**Its tone** is softer than a stereo card's, as the highest notes are held back:

![Loudness at the headphone socket for each pitch: level up to about 7,000 Hz, then falling steeply](images/sound-headphone-tone.svg)

| Pitch | Loudness |
|---:|---:|
| 30 Hz | -3.4 dB |
| 60 Hz | -1.2 dB |
| up to about 4,000 Hz | 0 dB |
| 6,000 Hz | +0.6 dB |
| 9,100 Hz | -1.2 dB |
| 10,900 Hz | -4.6 dB |
| 12,900 Hz | -10.5 dB |
| 15,400 Hz | -18.2 dB |
| 18,300 Hz | -26.7 dB |

**The last voice is louder.** Of the voices switched on, the highest-numbered one comes out about 10 dB louder than the rest. This happens only here,
not on a stereo card.

**The old Apple II speaker** goes through the same volume setting. Its tone is about 2.5 dB quieter than one voice at full volume.

**In Cortland:** mono sound now has all of this: the volume steps, the tone, the louder last voice and the old speaker's loudness. Stereo sounds like a stereo
card, but the volume setting and the old speaker still work there, which they don't on a real card.

### Things that were already right

- **Voices add up.** Twice as many voices give twice the signal, measured up to 28 at full volume.
- **Fewer voices switched on means louder.** With 8 switched on, each is about 10 dB louder than with 30.
- **Stopping and starting.** A zero in the sound data stops a voice in every mode. Some modes then start again from the beginning, others
  carry on from where they were.
- **Left and right.** Odd channels are on the left and even ones on the right.
- **A stereo card isn't affected by the IIGS's volume setting**, and doesn't get the old Apple II speaker's sound. It takes the sound before both.

## How close is it now?

The same test, from the real IIGS and from Cortland. "Normally" is the middle value of all the differences; levels too quiet to measure are left out.

| What | Normally apart by |
|---|---:|
| The headphone socket's volume steps | 0.05 dB or less |
| One voice controlling another | 0.1 dB or less |
| Very small waves | 0.12 dB |
| Small waves away from the middle | 0.2 dB |
| Space Quest III's theme, each second | 0.1 to 0.3 dB |

The quietest small waves, close to the recording's noise, are further off: up to 9 dB in the worst case.

## Still to be measured

| What | Notes |
|---|---|
| ROM 03, and other ROM 01 machines | The same test on each. They may differ |
| How long the sound chip's registers take to answer | Needs a new timing test on the IIGS |
| The speaker inside the case | Only the headphone socket and the card were recorded |
| Distortion of very loud sound | Many voices at full volume distort a little inside the IIGS. Heard in the recording, not in Cortland |

## The exact numbers

For anyone writing IIGS software or an emulator. The output of a voice is

    (wave_byte - 128) * LEVEL[volume] / 65280

where LEVEL is this table for volumes 0 to 255:

<details open>
<summary>The table of 256 volumes</summary>

    0, 2, 2, 3, 4, 5, 6, 8, 10, 13, 16, 21, 26, 34, 43, 55,
    70, 86, 108, 136, 183, 230, 302, 386, 509, 616, 756, 904, 1095, 1264, 1467, 1673,
    1909, 2096, 2300, 2521, 2752, 2981, 3214, 3465, 3720, 3960, 4199, 4454, 4717, 4976, 5239, 5524,
    5813, 6072, 6320, 6585, 6856, 7122, 7391, 7677, 7964, 8233, 8497, 8779, 9067, 9349, 9633, 9916,
    10175, 10417, 10668, 10936, 11211, 11479, 11751, 12040, 12330, 12599, 12863, 13145, 13435, 13717, 14002, 14309,
    14620, 14895, 15154, 15433, 15719, 15997, 16279, 16578, 16878, 17157, 17431, 17723, 18023, 18314, 18609, 18917,
    19211, 19477, 19737, 20016, 20302, 20580, 20861, 21160, 21460, 21736, 22008, 22299, 22599, 22890, 23183, 23502,
    23822, 24105, 24373, 24661, 24956, 25242, 25531, 25841, 26150, 26435, 26715, 27015, 27321, 27620, 27923, 28158,
    28294, 28475, 28731, 29007, 29291, 29567, 29845, 30144, 30443, 30717, 30986, 31275, 31574, 31862, 32154, 32472,
    32792, 33069, 33331, 33615, 33905, 34186, 34472, 34780, 35087, 35369, 35646, 35944, 36250, 36548, 36850, 37164,
    37465, 37731, 37989, 38267, 38555, 38834, 39117, 39421, 39726, 40004, 40276, 40569, 40872, 41165, 41462, 41788,
    42113, 42394, 42660, 42949, 43245, 43532, 43825, 44138, 44450, 44736, 45017, 45319, 45630, 45932, 46237, 46543,
    46818, 47069, 47325, 47603, 47890, 48167, 48448, 48751, 49055, 49329, 49599, 49892, 50192, 50483, 50780, 51107,
    51429, 51706, 51969, 52255, 52549, 52834, 53124, 53436, 53747, 54033, 54312, 54612, 54921, 55223, 55529, 55851,
    56177, 56484, 56777, 57070, 57363, 57657, 57950, 58243, 58536, 58829, 59123, 59416, 59709, 60002, 60295, 60589,
    60882, 61175, 61468, 61762, 62055, 62348, 62641, 62934, 63228, 63521, 63814, 64107, 64400, 64694, 64987, 65280,

</details>

- 32 to 224 can be trusted best: measured with one voice and with eight, and smoothed over three steps.
- 16 to 31 were measured, but get close to the recording's noise.
- 225 to 254 are a straight line between two measured points. 0 to 15 are too quiet to measure, and are estimates.

**Small waves.** The steps between two data bytes are uneven. In steps of the wave, before the volume:

    LEVEL2[d] = LEVEL2[d - 1] + 1 - J(volume) * CARRY[number of 0 bits at the end of d]      d = 1 to 255
    CARRY = 0.03, 0.045, 0.13, 0.254, 0.507, 0.611, 0.8, 1        for 0 to 7 bits (7 is the step from $7F to $80)
    J     = 0.8 at volume 255, 0.9 at 192, 1.2 at 128, 1.5 at 96, 2.2 at 64, 3.2 at 48, 5.65 at 32, 6.85 at 24

Between those volumes, J is a straight line in 1 / volume. Subtract LEVEL2[128], scale so that a full-size wave is as loud as LEVEL says, and use the result in
place of `wave_byte - 128`. At low volumes some steps go backwards, as they do on the real chip. This was fitted to the measurements, not taken from
the chip's design.

**The headphone socket.** The tone fits a first-order high-pass at 32.7 Hz, a first-order low-pass at 6,736 Hz and two second-order low-passes, 8,801 Hz (Q 1.034)
and 11,537 Hz (Q 1.385), within 0.25 dB. The last voice is louder by 10.1 dB with 30 switched on, as if its level were held through the chip's two refresh turns.

Also:

- **AM:** the control byte goes through the LEVEL table in place of the volume register. Only an odd voice in mode 2 does it, only to the next voice, and also while
  halted. The control wave loops as in free run, keeping the remainder.
- **Hand-over:** when an odd voice in swap mode ends, its even partner's next turn gives nothing and its first byte plays one scan later. Two 32-byte
  waves handing over to each other repeat every 65 scans, not 64.
- **Loudness** is proportional to 1 / (voices enabled + 2).
- **Sharing a note between left and right:** splitting the volume number in two makes the note too quiet on the real chip. Choose two volumes whose
  *levels* in the table add up to the wanted one.

Apple and Apple IIGS are trademarks of Apple Inc. Cortland has no connection with Apple.
