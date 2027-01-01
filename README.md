# 🦌 Ravenstag

This is a dark, *Hannibal* themed skin for AO3. It's Wine red, Antique Gold, bone, and a little blood.

---

##  How to get the skin (no coding required)

You need an AO3 account and be logged in. You’ll need to make **two** skins (one main and one small for the header on a phone). You only hit the use button on the second one.

### Part 1: The main skin

1. Open [**ravenstag-main.css**](ravenstag-main.css) (by right clicking or long pressing it).
2. Hit the **copy raw file** button (the two overlapping squares at the top right
3. Go to [AO3](https://archiveofourown.org) and log in.
4. Click **Hi (your name)** -> **My Dashboard**
5. Click on **skins** and then **create site skin**
6. In the **title** put `Ravenstag yourname`. (AO3 won’t allow 2 skins with the same name use your own username if you want).
7. Click inside the big **CSS** box and paste.
8. Click **Submit**.

**Do not press Use yet!**

### Part 2: The phone header

1. Open [**ravenstag-mobile.css**](ravenstag-mobile.css) and copy it the same way.
2. Back at AO3 go to **skins** and click **create site skin** again.
3. Title it `Ravenstag Mobile yourname`.
4. Paste into the **CSS** box.
5. Go to **advanced** and under **choose @media** check the box that says `only screen and (max-width: 42em)`
6. Still in advanced, click **Add parent skin** and in the field that appears under the **Parent #1** field, type what you called your first skin in part 1 and select it from the suggestions.
7. Click **Submit**.
8. Now hit **Use**.

**Done. Bon appétit.** 🍽️

You will get the picture header for phones and the slim banner for computers.

### Something doesn’t look right?

| Problem | Fix |
|---|---|
| No colors or pictures | Check that you are logged in and pressed **Use** on the **Mobile** skin. |
| Only the phone header changed, or only on a computer it looks plain | The Mobile skin is missing its parent. Edit it and add your Part 1 skin. |
| The computer shows the big phone picture | Edit the Mobile skin and redo step 5 of Part 2. |
| “Title has already been taken” | Pick a more unique name. |
| I want the old AO3 back | Go to **Skins** and click **Revert to Default Skin**. |

When you update later, go to your skin on AO3, edit it, delete all the css and paste the new code and click submit.

---

##  A tour

### Home page on a computer

Slim picture banner, a Find your favourites card (with Will and Winston) and the News is now Tattlecrime.

<img src="screenshots/desktop-header-mainpage.png" alt="Desktop home page with the picture banner, favorites card and Tattlecrime news heading" width="100%">

### Home page on a phone

The phones get a picture header and the site name in fancy gold script.

<img src="screenshots/mobile-mainpage.jpeg" alt="Phone home page with the picture header" width="380">

### Phone Dashboard

Your mobile dashboard. The buttons surround Hannibal at his desk.

<img src="screenshots/mobile-dashboard.jpeg" alt="Phone Dashboard with buttons around Hannibal at his desk" width="380">

### Title and first note

Antlers on either side of the title and above the first note an appetiser (named after an episode of the show). Each story gets a different one based on its id number.

<img src="screenshots/antlers-first-note.jpeg" alt="Work title between antlers, with a course name above the first note" width="380">

### End note and kudos

Last end note gets a dessert course (again named from the id number). Below this is a chibi pic and the kudos.

<img src="screenshots/kudos-end-note.jpeg" alt="Dessert course name above the end note, buttons and kudos picture" width="380">

### Gilt frame

There is a thin gilt frame around the tag/ stats box on a work (and works in a list).

<img src="screenshots/gold-frame.jpeg" alt="Tag and stats box inside a gold frame" width="380">

### Comment box

Whilst you are typing your comment Hannibal and a very pink tablet are waiting.

<img src="screenshots/comment-box.jpeg" alt="Comment box with artwork behind the writing area" width="380">

### Footer

The footer now reads like a menu and the stag sees you out. *bon appétit*

<img src="screenshots/footer.jpeg" alt="Footer with menu-style labels and a stag figure" width="380">

---

##  What’s inside

- Dark theme across listings, work pages, comments, dashboards, forms and pop-ups
- A picture header on phones and a CSS-drawn banner on wider screens
- Gilt frames around work blurbs and the tag box
- Tags colored by role (warnings, relationships, characters, freeforms)
- Antlers on either side of work titles
- Artwork behind the comment box, bookmark form, profile editor, dashboard and report form
- Tidier layouts for Subscriptions, Edit Multiple Works and your own Dashboard
- Small nods to the show: course names above fic notes (*Antipasto*, *Dolce* and friends, chosen by work ID), *Tattlecrime* above comments, a menu-style footer

##  Files

| Path | What it is |
|---|---|
| `ravenstag-main.css` | The main site skin. Works on every screen size. |
| `ravenstag-mobile.css` | Add-on for screens up to 42em. Needs the main skin as its parent. |
| `images/` | Artwork used by the skins |
| `screenshots/` | Pictures shown in this README |

The CSS loads images straight from this repo’s `main` branch, so you don’t need to download or upload any of them. Renaming or moving an image will break it for everyone using the skin.

##  Palette

| Name | Hex | Used for |
|---|---|---|
| Ground | `#12080b` | Page background |
| Cellar | `#1a0e12` | Cards and panels |
| Smoke | `#2a161c` | Buttons |
| Line | `#35222a` | Hairlines |
| Ash | `#d0c5b3` | Body text |
| Bone | `#e6dac6` | Headings |
| Brass | `#c6a769` | Links and labels |
| Dim brass | `#8e7b52` | Small show labels |
| Garnet | `#6f1a28` | Deep accents |
| Claret | `#a8283b` | Hover edges |
| Fern | `#8aa392` | Fandoms and notices |
| Amber | `#e08a3c` | Warnings |

##  Customizing

The CSS is split into numbered sections with comments explaining what to change.

| I want to change… | Look in |
|---|---|
| Base colors and fonts | Section 1 |
| Menu bar and search box | Section 2 |
| Buttons and fields | Section 3 |
| Work blurbs and tags | Section 4 |
| Story text size and width, title antlers | Section 5 |
| Comments and kudos | Section 6 |
| Dashboard, subscriptions, forms | Section 7 |
| Show references | Section 7b |
| Home page favorites and comment box art | Section 7c |
| Pop-ups, bookmark form, profile editor | Section 8 |
| Desktop banner | Section 9 |
| Abuse report form | Section 10 |
| Phone header picture and name pill | `ravenstag-mobile.css` |

**Bigger story text:** add this to the main skin.

```css
#chapters div.userstuff { font-size: 1.2em; }
#chapters div.userstuff div.userstuff { font-size: 1em; }
```

**Different phone header picture:** replace `images/header.png`. The current shape is 2048 × 768. For another shape, change the `37.5%` padding to `height ÷ width × 100`.

##  Notes for developers

- **`!important` is deliberate.** AO3’s header, search and footer rules are very specific. Remove one only after checking the result in Preview. The notes in the CSS were checked against AO3 v1.20.0.1.
- **The mobile skin overrides Section 9.** If you change a header property there, check that the add-on still resets it.
- **Footer stag:** change the picture height and the top padding together (padding about 1.3em taller).
- **Modern browsers:** several features rely on `:has()`, so older browsers will miss them.
- **Fonts:** AO3 skins generally can’t load web fonts. The script and Didone faces show on devices that have them (mostly Apple), with fallbacks elsewhere.
- **Debugging:** comment out one section at a time and check Preview.

## 🩸 Disclaimer

An unofficial, non-commercial fan project. Not affiliated with AO3, the Organization for Transformative Works, NBC, or anyone involved in *Hannibal*.
