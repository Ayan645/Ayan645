[← Ayan Sheikh](https://github.com/Ayan645) &nbsp; / &nbsp; [TransitLens AI →](transitlens.md)

# CineBlack

**Under research** &nbsp; · &nbsp; LCD displays and video processing

**Can a dark scene look deeper on an LCD without losing the folds in a black jacket?**

A jacket that should look black can look grey. Turn the brightness down too far and it becomes a silhouette. CineBlack compares two ways to darken a scene against the original picture, with the TV settings held constant.

## Experiment design

The test uses one short sequence on one LCD TV. A near-black step chart checks whether adjacent shades stay distinct. A jacket in a dim room tests texture, and a cut to a bright window tests how quickly the picture settles.

| Version | What changes | What I’ll look for |
| --- | --- | --- |
| Reference | Original frames, fixed TV settings | Which steps and fabric details can I see? |
| Fixed curve | One tone curve for the entire clip | Do separate shades of grey collapse into one? |
| Scene-aware curve | The curve adapts to each shot | Does the image flicker or brighten late at a cut? |

I’ll keep the room lighting, picture mode and input range the same across runs. I’ll shuffle the versions before viewing and mark any distracting changes with a timecode.

## What would count as progress?

I’ll compare each version with the original using three questions.

1. **Shadows** · Does the room look darker while every step visible in the original stays visible?
2. **Texture** · Can I still see the jacket folds and the detail in the window?
3. **Motion** · Does the cut feel natural, without flicker or a delayed change in brightness?

A darker picture only counts as progress if it passes all three checks.

Changing pixel values and controlling the TV’s physical backlight are separate experiments. I’ll reserve any claim about a lower measured black level for a test with a light meter.

*The viewing record will pair each observation with a shot and timecode.*
