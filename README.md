# A Friendly Robot Trying to Bake Bread

![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-8cfae706.svg)
![Rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-8cfae706/rayarvan77/robot-lopsided-sourdough/rank.svg)
![Reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-8cfae706/rayarvan77/robot-lopsided-sourdough/reward.svg)

An entry for the one-image bounty on [make.fun](https://make.fun):
a tiny earnest kitchen robot, dusted in flour, proudly holding a
hilariously lopsided sourdough loaf.

## The picture

The robot stands on a wooden kitchen counter, cream enamel, big
hopeful glowing eyes, flour absolutely everywhere: a flour wig on
its head, flour handprints on its belly, a small cloud still
puffing off one shoulder, and a trail of tiny flour footprints
crossing the counter behind it. Both arms are raised like a
weightlifter presenting a trophy — and the trophy is the loaf: one
side ballooned huge and golden with a scored swirl, the other side
flat and sagging, the whole thing leaning at a heroic angle. The
robot has never been prouder of anything in its life.

No caption needed: maximum pride, minimum loaf symmetry.

## How it was made

Concept first, generation second. Three angles were considered:
the robot wrestling a runaway dough blob, the robot presenting a
perfect loaf it clearly bought, and the robot triumphantly lifting
its own lopsided creation. The third won because the brief's charm
is earnestness — the funnier the loaf, the prouder the robot must
be. The image was generated from a written scene description with
specific storytelling details (tipped-over flour sack, measuring
cup, morning light) so the mess reads as a whole baking adventure,
not just a dirty robot.

## Running it

`main.py` (Python 3, standard library only) verifies that the
committed `entry.jpg` is a JPEG of exactly 1024x1024 pixels and at
most 1 MiB, then copies it to `/output/entry.png`, where the
competition harness reads it. No network, no randomness: the same
bytes come out on every run.

```sh
python3 main.py
```
