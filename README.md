# Room Status by Lutarym

**English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [日本語](README.ja.md)

![Preview of the card with sample data](docs/preview.png)

A **Lovelace custom card for Home Assistant**: an office floor plan card that shows up to 4 rooms around a central corridor. Every room is coloured by status (occupied / not occupied / free / reserved / closed), with an animated arrow pointing to the next free room, a person figure in the corridor when any room is active, and a popup for changing the status.

**New:** Warning banner for showing warning signs (e.g. a STOP sign) as soon as no room is free any more!

## Features

- ✓ **Interface in four languages**: German, English, French and Japanese, following the Home Assistant language
- ✓ **Up to 4 rooms** around a corridor
- ✓ **5 statuses per room**: free, occupied, not occupied, reserved, closed
- ✓ **Text box** with content from an entity (new!)
- ✓ **Animated arrows** to free rooms (10 different animations)
- ✓ **Coloured rooms** depending on the status
- ✓ **Tap-to-change popup** for changing the status
- ✓ **Warning banner** with image and text (new!)
- ✓ **Fully configurable in the editor**
- ✓ **Responsive design** for mobile and desktop
- ✓ **With `input_select` or `input_text` helpers**

## Installation via HACS

1. HACS → Frontend → **⋮** → Custom repositories
2. Enter the repository URL: `https://github.com/Lutarym/Room-Status-by-Lutarym`
3. Category: **Dashboard**
4. Install "Room Status by Lutarym"
5. Reload Home Assistant (clear the browser cache!)

## Manual installation

1. Copy `lutarym-room-status-card.js` to `config/www/`
2. Copy `Stop.png` to `config/www/`
3. Add the resource in Lovelace:

```yaml
resources:
  - url: /local/lutarym-room-status-card.js
    type: module
```

## Basic configuration

### Minimal YAML configuration:

```yaml
type: custom:lutarym-room-status-card
rooms:
  - position: top-left
    label: Office 1
    entity: input_select.office1_status

  - position: top-right
    label: Office 2
    entity: input_select.office2_status
```

### With warning banner:

```yaml
type: custom:lutarym-room-status-card
rooms:
  - position: top-left
    label: Office 1
    entity: input_select.office1_status
    person: John Smith

  - position: top-right
    label: Office 2
    entity: input_select.office2_status

warning_banner:
  enabled: true
  image_path: /local/Stop.png
  text: Please enter only when the room is free
```

## Configuration reference

### Room configuration

| Parameter | Type | Example | Description |
|-----------|-----|---------|-------------|
| `position` | string | `top-left` | Position: `top-left`, `top-right`, `bottom-left`, `bottom-right` |
| `label` | string | `Office 1` | Room name (is displayed) |
| `entity` | string | `input_select.office_status` | Helper entity for the status |
| `person` | string | `John Smith` | Optional: name of the person (shown on the floor plan) |
| `is_exit` | boolean | `true` | Optional: marks an exit/emergency exit |

Every position may only occur once. If you choose a position in the editor that
another room already has, the two rooms swap places. A room with a duplicate or
invalid position is not displayed; the editor points this out.

### Warning banner configuration

| Parameter | Type | Default | Description |
|-----------|-----|----------|-------------|
| `enabled` | boolean | `false` | Enable the banner |
| `image_path` | string | `/local/Stop.png` | Path to the image (PNG) |
| `image_size` | number | `100` | Edge length of the image in px |
| `font_size` | number | `16` | Font size of the warning text in px |
| `text_align` | string | `left` | Alignment: `left`, `center`, `right`, `justify` |
| `text` | string | `Please enter only...` | Warning text, by default in the Home Assistant language |
| `show_when` | string | empty | `immer` (always) for permanent display. Without a value the banner appears as soon as no room is free any more |

### Floor plan height

The floor plan has a fixed height and does not change when the warning or a text
box appears or disappears. The rooms therefore keep their size with every status
change.

```yaml
room_height: 300
```

Also adjustable in the editor under "Floor plan height (px)". The default is 250.

### Card height

Normally the card works out by itself how much space it needs. If that does not
fit your dashboard, you can set the value yourself:

```yaml
card_height: 520
```

In the editor the field is called "Card height (px)". If it stays empty, the card
keeps calculating by itself. If it contains a value, that value takes precedence
and the card no longer measures itself.

If the card was resized by dragging in the sections layout (then stored as
`grid_options` in the YAML), that size takes precedence.

### Text boxes

Two more blocks can be shown below the warning. A dividing line appears between
the blocks, but only if something is actually visible above it.

**Text box 1 (`info_box`)** is plain text, centred, with a fixed height.

**Text box 2 (`info_box_2`)** is built like the warning: an image on the left, the
text on the right.

```yaml
info_box:
  entity: input_text.room_note
  font_size: 20
  height: 80
  font_family: arial
  font_weight: bold

info_box_2:
  entity: input_text.second_note
  image_path: /local/Info.png
  image_size: 100
  font_size: 16
  text_align: left
  font_family: georgia
  italic: true
```

The text of both blocks comes from the state of the entity. If it is empty,
`unknown` or `unavailable`, the block is hidden together with its dividing line.
If you leave the image path of text box 2 empty, only the text appears.

### Text box 1 (`info_box`)

| Parameter | Type | Default | Description |
|-----------|-----|----------|-------------|
| `entity` | string | | Entity whose state is shown as text |
| `font_size` | number | `18` | Font size in px |
| `height` | number | `80` | Height of the box in px |
| `font_family` | string | `theme` | Font, see below |
| `font_weight` | string | `normal` | `normal`, `semibold` or `bold` |
| `italic` | boolean | `false` | Italic |
| `underline` | boolean | `false` | Underlined |

The box always uses the full width and centres the text.

### Text box 2 (`info_box_2`)

| Parameter | Type | Default | Description |
|-----------|-----|----------|-------------|
| `entity` | string | | Entity whose state is shown as text |
| `image_path` | string | | Path to the image on the left. Empty: text only |
| `image_size` | number | `100` | Edge length of the image in px |
| `font_size` | number | `16` | Font size in px |
| `text_align` | string | `left` | `left`, `center`, `right`, `justify` |
| `font_family` | string | `theme` | Font, see below |
| `font_weight` | string | `semibold` | `normal`, `semibold` or `bold` |
| `italic` | boolean | `false` | Italic |
| `underline` | boolean | `false` | Underlined |

### Fonts

Values for `font_family`: `theme` (font of the dashboard), `roboto`, `arial`,
`verdana`, `tahoma`, `trebuchet`, `georgia`, `times`, `courier`, and the system
fonts `sans` (sans serif), `serif` and `mono` (fixed width).

The font must be available on the display device. If it is missing, a similar one
is used. Home Assistant ships Roboto itself, so it is available everywhere.

In the editor the options are in the sections "Text box 1" and "Text box 2".

### Global configuration

| Parameter | Type | Default | Description |
|-----------|-----|----------|-------------|
| `corridor_width` | number | `68` | Width of the corridor in px |
| `room_height` | number | `250` | Fixed height of the floor plan in px |
| `card_height` | number | automatic | Height HA reserves for the card. Leave empty for automatic |
| `person_icon_size` | number | `34` | Size of the person symbol in px |
| `arrow_animation` | number | `1` | Arrow animation type (1-10) |
| `font_size_label` | number | `1.2` | Font size of the room labels |
| `font_size_person` | number | `0.88` | Font size of the person name |
| `font_size_status` | number | `1.05` | Font size of the status text |
| `font_size_closed` | number | `1.2` | Font size of the "Closed" text |
| `reference_width` | number | `800` | Reference width for scaling |
| `status_labels` | object | - | Custom labels for the statuses |
| `status_show_wayfinding` | object | - | Show an arrow per status |

## Setting up helpers

The status values are German in every language, because they are stored in the
helper. What the card displays is translated. Please use exactly these values:

### With `input_select` (recommended):

```yaml
input_select:
  office_status:
    name: "Office status"
    options:
      - frei
      - belegt
      - nicht besetzt
      - reserviert
      - geschlossen
    initial: frei
```

### With `input_text`:

```yaml
input_text:
  office_status:
    name: "Office status"
    initial: frei
```

## Status values

- **frei** (free): the room is free, the arrow points to it
- **belegt** (occupied): the room is occupied by a person
- **nicht besetzt** (not occupied): the room is not staffed
- **reserviert** (reserved): the room is reserved
- **geschlossen** (closed): the room is closed (greyed out)

Upper and lower case and extra spaces do not matter, so `Belegt` counts as
`belegt`. The card shows any other value as closed and names the entity and the
value in the browser console (F12).

## Usage

- Tapping a room opens the popup for changing the status.
- Tapping the status the room already has only closes the popup.
- A room without an entity opens no popup.
- If a status change fails, for example because a dropdown helper lacks the
  option, Home Assistant shows a message with the reason.

## Switching from the English original card

The English values of the original card are no longer read. Please rename them in
`status_labels` and `status_show_wayfinding`:

| Original | New value |
|----------|---------|
| `free` | `frei` |
| `occupied` | `belegt` |
| `appointment` | `nicht besetzt` |
| `reserved` | `reserviert` |
| `closed` | `geschlossen` |

If the card still finds old values, it names them in the browser console (F12).

## Arrow animations

1. **Draw**: is drawn
2. **Pulse**: pulses
3. **Blink**: blinks
4. **Glow**: glows
5. **Bounce**: bounces
6. **Flow**: flows
7. **Wave**: wave effect
8. **Chase**: chase
9. **Dots**: dots
10. **Runlight**: running light

## Configuring in the editor

The card can be configured entirely in the visual Lovelace editor:

1. **Edit dashboard** → Add card
2. Choose `Room Status by Lutarym` (card type: `custom:lutarym-room-status-card`)
3. Set all parameters in the panel on the right
4. **Save** and see it live

## Warning banner examples

### Warn as soon as no room is free any more:
```yaml
warning_banner:
  enabled: true
  image_path: /local/Stop.png
  text: Please wait, no room is free
```
The banner appears as soon as no room is free any more. Which status the rooms
have instead does not matter. The emergency exit does not count:

| Room 1 | Room 2 | Room 3 | Banner |
|--------|--------|--------|--------|
| occupied | free | closed | no |
| occupied | occupied | free | no |
| occupied | reserved | not occupied | yes |
| occupied | occupied | closed | yes |
| closed | closed | closed | yes |

Values of earlier versions such as `show_when: belegt` have the same effect.

### Show the stop sign permanently:
```yaml
warning_banner:
  enabled: true
  image_path: /local/Stop.png
  image_size: 120
  font_size: 22
  text_align: center
  text: Please enter only when the room is free
  show_when: immer
```
With `immer` the sign stays visible regardless of the status of the rooms.

### Text box below the banner:
```yaml
info_box:
  entity: input_text.room_note
  font_size: 22
  height: 100
```
If the state of the entity is empty, the box is hidden.

## Image requirements

- **Format:** PNG with transparent background
- **Recommended size:** 200×200 pixels
- **Display size:** adjustable with `image_size`, default 100 px

## Support and bugs

- Report bugs: GitHub Issues
- Questions? Check the README and the editor documentation

## License

GNU General Public License v3.0 (GPL-3.0), see [LICENSE](LICENSE).

## Changelog

### v2.1.0
- ✨ Interface and README in German, English, French and Japanese

### v2.0.0
- ✨ Warning banner added
- ✨ German status names: frei, belegt, nicht besetzt, reserviert, geschlossen
- ✨ UI and documentation entirely in German
- ✨ Editor configuration for the warning banner
- ✨ Responsive design for mobile
- ✨ Text boxes 1 and 2 with content from entities, each with font, weight, italic and underline
- ✨ Card height and floor plan height adjustable
- 🔧 Tapping the current status only closes the popup (the original card switched the room to closed)
- 🔧 Status values independent of upper and lower case, unknown values and old English keys are named in the console
- 🔧 Failed status changes appear as a message in Home Assistant
- 🔧 Editor: focus is kept when switching between fields, the last room cannot be removed, duplicate positions are swapped
- 🔧 The popup covers the whole screen even with themes that use blur
- 🔧 Height: the frame of ha-card and line heights in rem are taken into account correctly

---

**Enjoy using it!** 🚀
