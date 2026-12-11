# Dandelion — a travel diary where little “you” keeps living

<p align="center">
  <img src="images/scene1_bloom.png" width="150" alt="Scene 1: the dandelion blooms">
  <img src="images/scene2_wordmark.png" width="150" alt="Scene 2: the wordmark fades in">
  <img src="images/scene3_seed.png" width="150" alt="Scene 3: a seed lets go">
  <img src="images/scene4_sprout.png" width="150" alt="Scene 4: the seed lands and little you sprouts">
  <img src="images/page2_floral_dress.png" width="150" alt="Page 2: create little you">
  <img src="images/page3_world.png" width="150" alt="Page 3: my world map">
  <img src="images/page4_poznan.png" width="150" alt="Page 4: Poznań">
</p>

The screens of my app **Dandelion**, made for an iPhone 17 screen (402 × 874 pt).
A dandelion blooms, the name fades in, and one seed flies off to the next page. There it lands
and turns into **little “you”**, a small travel character that the user dresses and names.
On page 3 it shows you a 3D map of the world with a dandelion in every place you have been.
Tapping Poznań opens page 4, the home of little you in that city, with a journal, memories,
friends and a camera.

**Figma file:** [Dandelion — iPhone 17 frame](https://www.figma.com/design/8xekvq3jQdGKw630Sxp4cS/Untitled?node-id=2-581)

## Try it

- **Online:** open
  [the prototype in the browser](https://htmlpreview.github.io/?https://github.com/1214Yiran/yiran/blob/main/Dandelion_Splash/index.html)
- **Offline:** download this folder and double-click **`index.html`**. Everything (font, 3D code,
  characters) is inside that one file, so it works without internet.

Below the phone there are **Replay**, **Pause** and a timeline you can drag. When the animation
ends, page 2 is interactive. Type a name and press **Start the journey** (or the **看地图** button) to open the map.
The **第四页** button jumps straight to Poznań.

## Page 1 · Opening animation (60 fps)

| Time | Scene | What happens |
|---|---|---|
| 0 – 2.6 s | **1 · The dandelion appears** | Light comes down from the top. The stem grows up from the ground and the seeds grow out one by one, clockwise from the top. |
| 2.6 – 3.6 s | **2 · "dandelion" fades in** | The wordmark appears letter by letter, from blurred and widely spaced to sharp. |
| 4.25 – 7.75 s | **3 · A seed flies away** | A breeze tilts the flower. The seed at the **top right** shakes loose and floats away while the screen slides to page 2. |
| 7.75 – 9.4 s | **4 · Little “you” sprouts** | The seed lands, a ring of light opens, and the character pops up. The page controls fade in. |

Every frame is calculated from time and locked to **60 fps**.

## Page 2 · Create little “you”

<p align="center">
  <img src="images/page2_create_you.png" width="200" alt="Default look">
  <img src="images/page2_floral_dress.png" width="200" alt="Floral dress in lilac, named Yiran">
  <img src="images/page2_island.png" width="200" alt="Male, island outfit in coral">
</p>

| Control | What it does |
|---|---|
| **Female / Male** | Switch between the two sets of characters. |
| 👤 **Look** | Three characters for each gender, shown as face thumbnails. The ‹ › arrows also switch. |
| 👕 **Outfit** | **Shirt** (plain shirt), **Island** (hibiscus holiday shirt + light shorts), **Floral dress** (ditsy-flower top + little skirt). |
| 🎨 **Color** | Seven colours for the outfit. The flower prints are redrawn on the chosen colour. |
| 🧳 **Travel gear** | Luggage, sunglasses or glasses. |
| **Name** | The name appears on the tag above the head. **Start the journey** only works once there is a name. |
| **On the character** | Drag to turn it around. Tap it to make it jump. After *Start the journey* it cheers and says *Bon voyage!* |

Characters: [Kenney Mini Characters](https://kenney.nl/assets/mini-characters-1) (CC0), shown with
[Three.js](https://threejs.org/). I picked the six with the simplest clothes. Kenney colours its
models with one shared palette image, and its top quarter is empty, so each character gets its own copy
with the outfit painted into that free area. The shirt and trousers are found automatically from
the palette, and the dress gets an extra skirt.

## Page 3 · My world map

<p align="center">
  <img src="images/page3_world.png" width="180" alt="The whole map">
  <img src="images/page3_poznan.png" width="180" alt="Tap Poznań">
  <img src="images/page3_china.png" width="180" alt="Tap China">
  <img src="images/page3_usa.png" width="180" alt="Tap the United States">
</p>

A real world map floating in the same teal sea as page 1. Every place I have been (57 places in
12 countries) has a soft white dandelion standing on it.

| Action | What happens |
|---|---|
| **Drag / pinch** | Move around and zoom the map. |
| **Tap a dandelion** | The camera flies to that place, the dandelion bounces, and the city and country appear at the bottom. |
| **Tap a country** | The country lifts up a little and the camera zooms to fit all its dandelions. |
| **Little you (top left)** | My character from page 2 talks to me, e.g. *Poznań:* "This is where you lived for two years. Do you miss it today?", *New York:* "How's your life going today?", *Taiyuan:* "Are you homesick? I bet you're craving the noodles from home." |
| **‹ button** | Zoom back out, then back to page 2. |

Map data: [Natural Earth](https://www.naturalearthdata.com/) (public domain), turned into 3D country
blocks with Three.js. Countries that cross the 180° line (like Russia) are stitched back together.

## Page 3 update · gold homes

Poznań, Taiyuan and New York, the places I have lived, are pale-gold dandelions; every other place stays white.

## Pages 4–9 · Poznań

<p align="center">
  <img src="images/page4_journal.png" width="150" alt="The Poznań page with the journal open">
  <img src="images/page9_write.png" width="150" alt="Writing a diary page">
  <img src="images/page7_memory.png" width="150" alt="A memory">
  <img src="images/page6_add_friend.png" width="150" alt="Add a friend">
  <img src="images/page8_camera.png" width="150" alt="Camera">
</p>

**Page 4** is little you's home in Poznań: a clay-style 3D scene of the fountain by the library,
where little you and a friend walk, chat and sit on the bridge at random.

| Part | What it does |
|---|---|
| **Journal** (left) | A blue notebook. Tap to open; drag a page to turn to the day before or after; type a month / day / year to fly there. Tap a page to read or write it (page 9). |
| **Photo strings** (top) | Polaroids on twine. Tap one to open it big with its diary page (page 7). It can be deleted there. |
| **People** (bottom left) | Your friends. **+** opens page 6: dress them, upload a photo of them, say who they are, how you met, your memories and where they are now. |
| **Camera** (bottom right) | Page 8: put a photo on the camera screen, write a note, and hang it on the strings. |
| **The scene** | Will open *little you's day* (next step). |

**The cloud library.** Diary pages, people and photos are saved in a private database that belongs to the
Claude artifact (`store.js` in the source). Little you will later read it to live its own day.
This GitHub copy runs without that database, so what you write lasts only until you close the page.

*Photos and the diary entry in this public copy are placeholders; the real ones stay private.*

**Type:** DM Sans for the interface, Playpen Sans for anything written by hand, and the opening
wordmark's serif (Marcellus) for titles.

## Process

**1 · Layout.** I drew the layout in Figma: a circle for the flower head, a line for the stem,
and the word *dandelion*. The look combines two references: the glowing light and green ground of
a game app icon, and the radiating seeds of a dandelion logo.

**2 · Colour.** I tried several directions: the original dark teal, a light-blue sky with a navy
ground and a globe in the centre, and a lilac sky. Then I matched the colours of a game screenshot I
liked. In the end I went back to the clean first version: a teal-to-yellow-green sky, a light aqua
river and soft green land (`#72C19F`, lightened because the first green looked too harsh next to the water).

**3 · The ground.** It started as two symmetrical hills. I moved the river to the left, redrew it
from my own sketch as a planet with two pieces of land, and then made the curve of the planet flatter.

**4 · Page 2.** The first version was a *travel buddy* picker with all 16 Kenney characters
(left). Then I tried a hand-built character with smooth arms and legs (right), but it lost the
Kenney charm, so I went back to the first layout. I kept only the simpler characters and added gender,
outfits, colours and icon buttons.

<p align="center">
  <img src="images/process/page2_v1_travel_buddy.png" width="200" alt="Version 1: travel buddy">
  <img src="images/process/page2_v2_handbuilt.png" width="200" alt="Version 2: hand-built character">
</p>

**5 · Page 3.** The first map only showed my 2026 trips, and tapping Spain, Poland or China opened a
white info panel with a list of cities (below). It covered half the map, so I removed all panels: now
the map itself is the interface, and little you does the talking. I added every place I have ever
been, made the dandelion pins softer and simpler (a glowing puff like the seed on page 1, no outline),
and put the city and country name at the bottom of the screen.

<p align="center">
  <img src="images/process/page3_v1_spain.png" width="200" alt="Version 1: Spain panel">
  <img src="images/process/page3_v1_china.png" width="200" alt="Version 1: China panel">
</p>

**6 · Page 4.** The first version was an aerial map of the square; I changed it to an eye-level view
that matches my own photo of the fountain, rebuilt in soft clay. The journal went from a flat card to an
open notebook like the app *Paper*, then to a closed blue hardcover that opens. The photo string became
real twine with wooden pegs and polaroid frames.

## Colours

| Part | Colour |
|---|---|
| Sky (top → horizon) | `#4BA3A0` → `#53B4A8` → `#66DEC9` → `#7CDCB2` → `#9EE8A6` |
| Horizon glow | `#C8F5A6` |
| River | `#85E3DF` → `#7AD6D7` → `#67BCC3` |
| Land | `#72C19F` |
| Dandelion and wordmark | `#FFFFFF` with a soft glow |
| Buttons | `#1F6F6A` |

Wordmark and titles: **Marcellus**.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole prototype in one file. |
| `images/first_screen.svg` | The first screen (dandelion + ground) as editable vectors. |
| `images/*.png` | Screenshots of each page. |
| `images/process/` | Earlier versions of pages 2 and 3. |
