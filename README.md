# Phone recorder mount for the windscreen

A 3D printed mount to record drives with a phone, designed for a Volkswagen Polo Track and an iPhone 15.
By [Youngermaster](https://github.com/Youngermaster) (Juan Manuel Young Hoyos).

![The mount with a phone](renders/mount.png)

**Status: designed, not printed and not tried in a car.** The suction cups are the weak point: always
use the safety cord. Have someone qualified check it before you rely on it.

It uses two 55 mm suction cups (Homecenter 114333, metal hook removed) and holds a phone 66 to 82 mm
wide, in landscape. A 26 mm ball lets it aim at the road; the rear camera films the road and the front
camera films the cabin.

Also on [Printables](https://www.printables.com/model/1979243).

| Folder | What is in it |
| --- | --- |
| [`stl/`](stl/) | Print files, already in position |
| [`3mf/`](3mf/) | The same parts laid out on two plates, PETG and TPU |
| [`step/`](step/) | The whole assembly, to open in Fusion or any other CAD |
| [`cad/`](cad/) | The parametric source, in Partdown (Claude's 3D Builds) |
| [`renders/`](renders/) | Pictures |

![Section through the ball and the wedges](renders/section.png)

## Measure first

The knob of the cup was read off the shop's photos: 14.6 mm across, 10.5 mm high above its ring, 6 mm
hole with its middle 5.2 mm above the ring. Measure yours. If any differs by more than about 0.5 mm,
change the cup's sizes in `cad/cup.part.txt` and export again. Then print `stl/0-print-first-fit-cup.stl` and one
`stl/2-wedge.stl`: the knob should go in by hand and the wedge should pull it tight.

## Print

| File | Qty | Material | Walls / infill |
| --- | --- | --- | --- |
| `0-print-first-fit-cup` | 1 | PETG | 4 / 40 % |
| `1-base`, `1-holder`, `1-sliding-jaw` | 1 each | PETG or ASA | 4 / 40 % |
| `1-ball-neck` | 1 | PETG or ASA | 6 / 100 % |
| `1-ball-socket`, `1-ball-nut` | 1 each | PETG or ASA | 5 / 50 % |
| `1-jaw-knob` | 1 | PETG or ASA | 4 / 60 % |
| `2-wedge` | 2 | PETG or ASA | 4 / 100 % |
| `2-soft-pad-TPU` | 2 | TPU 95A | 3 / 100 % |

0.2 mm layers, no supports, files already in position. About 140 g of PETG and 9 g of TPU.

## Hardware

M3 button screws: 2 of M3 x 20 and 4 of M3 x 8. Seven M3 heat-set inserts (4 mm hole): 4 in the back of
the holder, 1 in the teeth side of the sliding jaw, 1 in the outer end of the knob, 1 in the back of
the base, pushed about 1.8 mm below the surface. One metre of strong cord.

## Assemble

1. Pull the hooks out of the cups. Put each knob in the base with its hole along the wedge slot, and
   push in a wedge, flat side toward the glass, until the cup sits tight.
2. Screw the socket to the holder with the four M3 x 8.
3. Slide the nut onto the neck from the square end, seat the ball, and turn the nut on by hand.
4. Put the square end in the base and fit an M3 x 20 across it.
5. Screw the other M3 x 20 through the sliding jaw from the phone side until its head is tight. Put
   the jaw on the holder, with the screw through the slot, and add the knob.
6. Slide the TPU pads into the two jaws.
7. Thread the cord through the eyes of the holder, the base and both wedges, and tie it to the stem of
   the rear-view mirror, short enough that the phone cannot reach the pedals.

## Every drive

- Clean the glass, press both cups hard, and pull on the mount before you drive off.
- Start recording before you move, and do not touch the phone while driving.
- Keep it out of the driver's view and away from the airbags.
- Take the mount and the phone down when you park in the sun: PETG and the soft PVC cups lose their grip
  in the heat.

## What was checked

- No parts overlap in the model, and the ball clears the base over its whole tilt, for windscreens
  about 18 to 60 degrees from level. The Polo's own angle has not been measured; 30 is assumed.
- The ball neck, printed solid in PETG at 50 C, passes an estimate for 400 g at 4 times gravity, with a
  factor of 3.2.
- By hand, with an iPhone 15, the upper cup carries about 0.35 kg at rest and 1.4 kg at 4 times gravity.
  The shop's page gives both 1.5 and 2.5 kg for these cups, so there is little margin. A lever-lock
  suction cup would hold better.
- Not checked: heat over time, how long the cups hold, vibration, and the real cup's sizes.

## Licence

[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Designed with the help
of AI (Claude).
