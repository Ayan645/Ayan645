[← Ayan Sheikh](https://github.com/Ayan645) &nbsp; / &nbsp; [TransitLens AI →](transitlens.md)

# CineBlack

**Under research** &nbsp; · &nbsp; LCD displays and video processing

In a night scene, a black jacket can look grey. Turn the brightness down too far and the jacket becomes a silhouette. I want to find out how much of that grey cast I can remove while keeping the folds visible.

## First experiment

I’ll compare three versions of the same short sequence on one LCD TV. The sequence will include a near-black step chart, a dim interior with a dark jacket and a cut to a bright window.

| Version | What changes | What I’ll look for |
| --- | --- | --- |
| Reference | Original frames, fixed TV settings | Which steps and fabric details can I see? |
| Fixed curve | One tone curve for the entire clip | Do separate shades of grey collapse into one? |
| Scene-aware curve | The curve adapts to each shot | Does the image flicker or brighten late at a cut? |

I’ll keep the room lighting, picture mode and input range the same across runs. I’ll shuffle the versions before viewing and mark any distracting changes with a timecode.

## What would count as progress?

A version has to look darker in a blind comparison while preserving the steps visible in the reference, the texture of the jacket and the detail in the window. If it only looks better on a still frame, it fails the motion test.

Changing pixel values and controlling the TV’s physical backlight are separate experiments. I’ll reserve any claim about a lower measured black level for a test with a light meter.

*Planned output · A repeatable comparison clip and a shot-by-shot record of where the treatment helps or hurts.*
