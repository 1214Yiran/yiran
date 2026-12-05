# Dandelion — Opening Logo Animation

<p align="center">
  <img src="images/scene1_bloom.png" width="190" alt="Scene 1: the dandelion blooms">
  &nbsp;
  <img src="images/scene2_wordmark.png" width="190" alt="Scene 2: the wordmark fades in">
  &nbsp;
  <img src="images/scene3_seed.png" width="190" alt="Scene 3: a seed lets go">
  &nbsp;
  <img src="images/page2.png" width="190" alt="The seed lands on page 2">
</p>

The splash animation for my app **Dandelion**, made for an iPhone 17 screen (402 × 874 pt).
The layout follows my own Figma frame. The look combines two references: the glowing light
and green ground of an app icon, and the radiating seeds of a dandelion logo.

**Figma file:** [Dandelion — iPhone 17 frame](https://www.figma.com/design/8xekvq3jQdGKw630Sxp4cS/Untitled?node-id=2-581)

## Watch it

- **Online:** open
  [the animation in the browser](https://htmlpreview.github.io/?https://github.com/1214Yiran/yiran/blob/main/Dandelion_Splash/index.html)
- **Offline:** download this folder and double-click **`index.html`**. It works without internet
  (the font is built in).

The page shows the animation inside an iPhone 17 frame, with **Replay**, **Pause** and a
timeline you can drag to look at any single frame.

## The three scenes (8.6 s, 60 fps)

| Time | Scene | What happens |
|---|---|---|
| 0 – 2.6 s | **1 · The dandelion appears** | Light comes down from the top. The stem grows up from the ground, the round centre pops in, and the seeds grow out one by one, clockwise from the top. |
| 2.6 – 3.6 s | **2 · "dandelion" fades in** | The wordmark appears letter by letter, going from blurred and widely spaced to sharp. |
| 4.25 – 8.6 s | **3 · A seed flies away** | A breeze tilts the flower. The seed at the **top right** shakes loose, turns into a small seed with its fluffy top, and floats away. The screen slides over to page 2, where the seed lands. |

Every frame is calculated from time, locked to **60 fps**, so the motion is the same on every
screen.

## Colours

| Part | Colour |
|---|---|
| Sky (top → horizon) | `#4BA3A0` → `#53B4A8` → `#66DEC9` → `#7CDCB2` → `#9EE8A6` |
| Horizon glow | `#C8F5A6` |
| River | `#85E3DF` → `#7AD6D7` → `#67BCC3` |
| Land on both sides | `#58A78A` |
| Dandelion and wordmark | `#FFFFFF` with a soft glow |

Wordmark font: **Marcellus**, 64 px.

## Files

| File | What it is |
|---|---|
| `index.html` | The animation. Everything is inside this one file. |
| `images/first_screen.svg` | The first screen (dandelion + ground, without the wordmark) as editable vectors. |
| `images/*.png` | Still frames from each scene. |
