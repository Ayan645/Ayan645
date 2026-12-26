[← Ayan Sheikh](https://github.com/Ayan645) &nbsp; / &nbsp; [CineBlack →](cineblack.md)

# TransitLens AI

**Under research** &nbsp; · &nbsp; Public transport and multilingual interfaces

Imagine standing at a busy station with a photo of a route board. You can recognise your destination, but you can’t read the directions. The useful answer might be as short as “Platform 2, to your left.” What evidence would make that answer trustworthy?

## First experiment

I’ll compare a direct Gemini response with a two-step approach. First, extract what the sign actually says and mark where each piece came from. Then explain the next step in the traveller’s preferred language.

| Test photo | Expected behaviour |
| --- | --- |
| Destination, platform and arrow are clearly connected | Give one short instruction and highlight the supporting part of the sign. |
| Two directions share a line colour | Ask which destination the traveller wants before choosing a direction. |
| Glare hides a platform number | Say which part is unreadable and suggest a closer photo. |
| A printed timetable is visible | Label times as scheduled. Leave live arrival predictions out. |

## What would count as progress?

I’ll start with Marathi, Hindi and English signs, including cropped and low-light versions of the same photos. I’ll compare the answers with human transcriptions and score three things separately.

- **Accuracy** — Did the answer preserve the destination, number and direction?
- **Uncertainty** — Did it ask for help when evidence was missing? How often did it guess?
- **Usefulness** — Could a first-time visitor choose the correct next step?

A confident wrong direction is the first failure I want to fix.

[View the project repository](https://github.com/Ayan645/TransitLens-AI)
