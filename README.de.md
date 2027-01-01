# Room Status by Lutarym

[English](README.md) · **Deutsch** · [Français](README.fr.md) · [日本語](README.ja.md)

![Vorschau der Karte mit Beispieldaten](docs/preview.png)

Eine **Lovelace Custom Card für Home Assistant**: eine Büro-Grundriss-Karte, die bis zu 4 Räume um einen zentralen Flur herum zeigt. Jeder Raum ist farbig nach Status gekennzeichnet (belegt / nicht besetzt / frei / reserviert / geschlossen), mit einem animierten Pfeil, der zum nächsten freien Raum zeigt, einer Personenfigur im Flur wenn irgendein Raum aktiv ist, und einem Popup zum Status-Wechsel.

**Neu:** Warning Banner zur Anzeige von Warnsignalen (z.B. STOP-Schild), sobald kein Raum mehr frei ist!

## Features

- ✓ **Oberfläche in vier Sprachen**: Deutsch, Englisch, Französisch und Japanisch, passend zur Sprache von Home Assistant
- ✓ **Bis zu 4 Räume** um einen Flur herum
- ✓ **5 Status pro Raum**: frei, belegt, nicht besetzt, reserviert, geschlossen
- ✓ **Textfeld** mit Inhalt aus einer Entität (neu!)
- ✓ **Animierte Pfeile** zu freien Räumen (10 verschiedene Animationen)
- ✓ **Farbige Raumdarstellung** je nach Status
- ✓ **Tap-to-Change Popup** zum Statuswechsel
- ✓ **Warning Banner** mit Bild und Text (neu!)
- ✓ **Vollständig im Editor konfigurierbar**
- ✓ **Responsive Design** für Mobil und Desktop
- ✓ **Mit `input_select` oder `input_text` Helpers**

## Installation via HACS

1. HACS → Frontend → **⋮** → Custom repositories
2. Repository URL eintragen: `https://github.com/Lutarym/Room-Status-by-Lutarym`
3. Kategorie: **Dashboard**
4. "Room Status by Lutarym" installieren
5. Home Assistant neu laden (Browser-Cache leeren!)

## Manuelle Installation

1. `lutarym-room-status-card.js` in `config/www/` kopieren
2. `Stop.png` in `config/www/` kopieren
3. Ressource in Lovelace hinzufügen:

```yaml
resources:
  - url: /local/lutarym-room-status-card.js
    type: module
```

## Grundkonfiguration

### Minimale YAML-Konfiguration:

```yaml
type: custom:lutarym-room-status-card
rooms:
  - position: top-left
    label: Büro 1
    entity: input_select.office1_status

  - position: top-right
    label: Büro 2
    entity: input_select.office2_status
```

### Mit Warning Banner:

```yaml
type: custom:lutarym-room-status-card
rooms:
  - position: top-left
    label: Büro 1
    entity: input_select.office1_status
    person: Max Müller

  - position: top-right
    label: Büro 2
    entity: input_select.office2_status

warning_banner:
  enabled: true
  image_path: /local/Stop.png
  text: Bitte erst eintreten wenn der Raum frei ist
```

## Konfigurationsreferenz

### Raum-Konfiguration

| Parameter | Typ | Beispiel | Beschreibung |
|-----------|-----|---------|-------------|
| `position` | string | `top-left` | Position: `top-left`, `top-right`, `bottom-left`, `bottom-right` |
| `label` | string | `Büro 1` | Raumname (wird angezeigt) |
| `entity` | string | `input_select.office_status` | Helper-Entität für Status |
| `person` | string | `Max Müller` | Optional: Name der Person (angezeigt auf dem Raumplan) |
| `is_exit` | boolean | `true` | Optional: Markiert Exit/Notausgang |

Jede Position darf nur einmal vorkommen. Wählst du im Editor eine Position, die
schon ein anderer Raum hat, tauschen die beiden Räume ihre Plätze. Ein Raum mit
doppelter oder ungültiger Position wird nicht angezeigt; der Editor weist darauf
hin.

### Warning Banner Konfiguration

| Parameter | Typ | Standard | Beschreibung |
|-----------|-----|----------|-------------|
| `enabled` | boolean | `false` | Banner aktivieren |
| `image_path` | string | `/local/Stop.png` | Pfad zum Bild (PNG) |
| `image_size` | number | `100` | Kantenlänge des Bildes in px |
| `font_size` | number | `16` | Schriftgröße des Warntextes in px |
| `text_align` | string | `left` | Ausrichtung: `left`, `center`, `right`, `justify` |
| `text` | string | `Bitte erst eintreten...` | Warntext, ohne Angabe in der Sprache von Home Assistant |
| `show_when` | string | leer | `immer` für Daueranzeige. Ohne Wert erscheint das Banner, sobald kein Raum mehr frei ist |

### Höhe des Raumplans

Der Raumplan hat eine feste Höhe und verändert sich nicht, wenn Warnhinweis oder
Textfeld ein- und ausgeblendet werden. Die Räume bleiben also bei jedem
Statuswechsel gleich groß.

```yaml
room_height: 300
```

Einstellbar auch im Editor unter "Höhe Raumplan (px)". Standard ist 250.

### Kartenhöhe

Normalerweise ermittelt die Karte selbst, wie viel Platz sie braucht. Passt das
in deinem Dashboard nicht, kannst du den Wert selbst vorgeben:

```yaml
card_height: 520
```

Im Editor heißt das Feld "Kartenhöhe (px)". Bleibt es leer, rechnet die Karte
wie bisher selbst. Steht ein Wert darin, hat dieser Vorrang, und die Karte
misst sich nicht mehr selbst.

Wurde die Karte im Abschnitte-Layout per Ziehen in der Größe geändert (steht
dann als `grid_options` in der YAML), hat diese Größe Vorrang.

### Textfelder

Unter dem Warnhinweis können zwei weitere Blöcke eingeblendet werden. Zwischen
den Blöcken erscheint eine Trennlinie, aber nur wenn darüber tatsächlich etwas
sichtbar ist.

**Textfeld 1 (`info_box`)** ist reiner Text, zentriert, mit fester Höhe.

**Textfeld 2 (`info_box_2`)** ist wie der Warnhinweis aufgebaut: links eine
Grafik, rechts der Text.

```yaml
info_box:
  entity: input_text.raum_hinweis
  font_size: 20
  height: 80
  font_family: arial
  font_weight: bold

info_box_2:
  entity: input_text.zweiter_hinweis
  image_path: /local/Info.png
  image_size: 100
  font_size: 16
  text_align: left
  font_family: georgia
  italic: true
```

Der Text beider Blöcke kommt aus dem Zustand der Entität. Ist er leer, `unknown`
oder `unavailable`, wird der jeweilige Block ausgeblendet, zusammen mit seiner
Trennlinie. Lässt du bei Textfeld 2 den Bildpfad leer, erscheint nur der Text.

### Textfeld 1 (`info_box`)

| Parameter | Typ | Standard | Beschreibung |
|-----------|-----|----------|-------------|
| `entity` | string | | Entität, deren Zustand als Text erscheint |
| `font_size` | number | `18` | Schriftgröße in px |
| `height` | number | `80` | Höhe des Feldes in px |
| `font_family` | string | `theme` | Schriftart, siehe unten |
| `font_weight` | string | `normal` | `normal`, `semibold` oder `bold` |
| `italic` | boolean | `false` | Kursiv |
| `underline` | boolean | `false` | Unterstrichen |

Das Feld nutzt immer die volle Breite und zentriert den Text.

### Textfeld 2 (`info_box_2`)

| Parameter | Typ | Standard | Beschreibung |
|-----------|-----|----------|-------------|
| `entity` | string | | Entität, deren Zustand als Text erscheint |
| `image_path` | string | | Pfad zur Grafik links. Leer: nur Text |
| `image_size` | number | `100` | Kantenlänge der Grafik in px |
| `font_size` | number | `16` | Schriftgröße in px |
| `text_align` | string | `left` | `left`, `center`, `right`, `justify` |
| `font_family` | string | `theme` | Schriftart, siehe unten |
| `font_weight` | string | `semibold` | `normal`, `semibold` oder `bold` |
| `italic` | boolean | `false` | Kursiv |
| `underline` | boolean | `false` | Unterstrichen |

### Schriftarten

Werte für `font_family`: `theme` (Schrift des Dashboards), `roboto`, `arial`,
`verdana`, `tahoma`, `trebuchet`, `georgia`, `times`, `courier`, sowie die
Systemschriften `sans` (serifenlos), `serif` (mit Serifen) und `mono`
(Festbreite).

Die Schrift muss auf dem Anzeigegerät vorhanden sein. Fehlt sie, wird eine
ähnliche verwendet. Roboto liefert Home Assistant selbst mit, sie ist also
überall verfügbar.

Im Editor stehen die Optionen in den Abschnitten "Textfeld 1" und "Textfeld 2".

### Globale Konfiguration

| Parameter | Typ | Standard | Beschreibung |
|-----------|-----|----------|-------------|
| `corridor_width` | number | `68` | Breite des Flurs in px |
| `room_height` | number | `250` | Feste Höhe des Raumplans in px |
| `card_height` | number | automatisch | Höhe, die HA für die Karte reserviert. Leer lassen für automatisch |
| `person_icon_size` | number | `34` | Größe des Personensymbols in px |
| `arrow_animation` | number | `1` | Pfeil-Animationstyp (1-10) |
| `font_size_label` | number | `1.2` | Schriftgröße Raumlabels |
| `font_size_person` | number | `0.88` | Schriftgröße Personenname |
| `font_size_status` | number | `1.05` | Schriftgröße Status-Text |
| `font_size_closed` | number | `1.2` | Schriftgröße "Geschlossen"-Text |
| `reference_width` | number | `800` | Referenzbreite für Skalierung |
| `status_labels` | object | - | Custom Labels für Status |
| `status_show_wayfinding` | object | - | Pfeil pro Status anzeigen |

## Helper einrichten

Die Statuswerte bleiben in jeder Sprache deutsch, weil sie im Helfer gespeichert
sind. Die Anzeige in der Karte ist übersetzt. Bitte genau diese Werte verwenden:

### Mit `input_select` (empfohlen):

```yaml
input_select:
  office_status:
    name: "Büro Status"
    options:
      - frei
      - belegt
      - nicht besetzt
      - reserviert
      - geschlossen
    initial: frei
```

### Mit `input_text`:

```yaml
input_text:
  office_status:
    name: "Büro Status"
    initial: frei
```

## Status-Werte (Deutsch)

- **frei**: Raum ist frei, Pfeil zeigt darauf
- **belegt**: Raum ist von Person besetzt
- **nicht besetzt**: Raum ist nicht besetzt
- **reserviert**: Raum ist reserviert
- **geschlossen**: Raum ist geschlossen (wird ausgegraut)

Groß- und Kleinschreibung sowie überzählige Leerzeichen spielen keine Rolle,
`Belegt` gilt also wie `belegt`. Einen anderen Wert zeigt die Karte als
geschlossen an und nennt Entität und Wert in der Browserkonsole (F12).

## Bedienung

- Tippen auf einen Raum öffnet das Popup zum Statuswechsel.
- Tippen auf den Status, den der Raum schon hat, schließt nur das Popup.
- Ein Raum ohne Entität öffnet kein Popup.
- Schlägt ein Statuswechsel fehl, zum Beispiel weil einem Dropdown-Helfer die
  Option fehlt, zeigt Home Assistant eine Meldung mit dem Grund.

## Umstieg von der englischen Originalkarte

Die englischen Werte der Originalkarte werden nicht mehr gelesen. In
`status_labels` und `status_show_wayfinding` bitte umbenennen:

| Original | Deutsch |
|----------|---------|
| `free` | `frei` |
| `occupied` | `belegt` |
| `appointment` | `nicht besetzt` |
| `reserved` | `reserviert` |
| `closed` | `geschlossen` |

Findet die Karte noch alte Werte, nennt sie diese in der Browserkonsole (F12).

## Pfeil-Animationen

1. **Draw**: Wird gezeichnet
2. **Pulse**: Pulsiert
3. **Blink**: Blinkt
4. **Glow**: Leuchtet
5. **Bounce**: Springt
6. **Flow**: Fließt
7. **Wave**: Welleneffekt
8. **Chase**: Verfolgung
9. **Dots**: Punkte
10. **Runlight**: Lauflicht

## Editor konfigurieren

Die Card kann vollständig im Lovelace-Editor visuell konfiguriert werden:

1. **Dashboard bearbeiten** → Karte hinzufügen
2. `Room Status by Lutarym` wählen (Kartentyp: `custom:lutarym-room-status-card`)
3. Alle Parameter im rechten Panel einstellen
4. **Speichern** und live sehen

## Warning Banner Beispiele

### Warnen, sobald kein Raum mehr frei ist:
```yaml
warning_banner:
  enabled: true
  image_path: /local/Stop.png
  text: Bitte warten, kein Raum ist frei
```
Das Banner erscheint, sobald kein Raum mehr frei ist. Welchen Status die Räume
stattdessen haben, spielt keine Rolle. Der Notausgang zählt nicht mit:

| Raum 1 | Raum 2 | Raum 3 | Banner |
|--------|--------|--------|--------|
| belegt | frei | geschlossen | nein |
| belegt | belegt | frei | nein |
| belegt | reserviert | nicht besetzt | ja |
| belegt | belegt | geschlossen | ja |
| geschlossen | geschlossen | geschlossen | ja |

Werte früherer Versionen wie `show_when: belegt` wirken genauso.

### Stopschild dauerhaft anzeigen:
```yaml
warning_banner:
  enabled: true
  image_path: /local/Stop.png
  image_size: 120
  font_size: 22
  text_align: center
  text: Bitte erst eintreten wenn der Raum frei ist
  show_when: immer
```
Mit `immer` bleibt das Schild sichtbar, unabhängig vom Status der Räume.

### Textfeld unter dem Banner:
```yaml
info_box:
  entity: input_text.raum_hinweis
  font_size: 22
  height: 100
```
Ist der Zustand der Entität leer, wird das Feld ausgeblendet.

## Bild-Anforderungen

- **Format:** PNG mit Transparenzhintergrund
- **Empfohlene Größe:** 200×200 Pixel
- **Anzeigegröße:** über `image_size` einstellbar, Standard 100 px

## Support und Fehler

- Fehler melden: GitHub Issues
- Fragen? README und Editor-Dokumentation prüfen

## Lizenz

GNU General Public License v3.0 (GPL-3.0), siehe [LICENSE](LICENSE).

## Changelog

### v2.1.0
- ✨ Oberfläche und README auf Deutsch, Englisch, Französisch und Japanisch

### v2.0.0 (Deutsch)
- ✨ Warning Banner Feature hinzugefügt
- ✨ Deutsche Statusnamen: frei, belegt, nicht besetzt, reserviert, geschlossen
- ✨ Alle deutsches UI und Dokumentation
- ✨ Editor-Konfiguration für Warning Banner
- ✨ Responsive Design für mobil
- ✨ Textfeld 1 und 2 mit Inhalt aus Entitäten, je mit Schriftart, Schriftstärke, kursiv und unterstrichen
- ✨ Kartenhöhe und Höhe des Raumplans einstellbar
- 🔧 Antippen des aktuellen Status schließt nur das Popup (die Originalkarte schaltete den Raum dabei auf geschlossen)
- 🔧 Statuswerte unabhängig von Groß- und Kleinschreibung, unbekannte Werte und alte englische Schlüssel werden in der Konsole genannt
- 🔧 Fehlgeschlagene Statuswechsel erscheinen als Meldung in Home Assistant
- 🔧 Editor: Fokus bleibt beim Wechsel zwischen Feldern, letzter Raum nicht entfernbar, doppelte Positionen werden getauscht
- 🔧 Popup deckt auch bei Themes mit Weichzeichner den ganzen Bildschirm ab
- 🔧 Höhe: Rahmen von ha-card und Zeilenhöhen in rem werden korrekt berücksichtigt

---

**Viel Erfolg bei der Nutzung!** 🚀
