<p align="center">
  <img src="https://raw.githubusercontent.com/Subnet-Zero/klap-homeassistant/main/docs/symbol.svg" width="88" alt="Klap for Home Assistant">
</p>

<h1 align="center">Klap for Home Assistant</h1>

This integration makes a flip-dot display with the firmware [fluepdot](https://github.com/Fluepke/fluepdot) a device in Home Assistant. That is the clattering kind of panel that used to sit above bus doors.

*Klap* is Danish for *flap*. [Klap](https://github.com/Subnet-Zero/klap) is also a small web app that puts messages and drawings on the display from a phone. It writes through this integration, but the integration works without it. Inside Home Assistant it is called **Flipdot (fluepdot)**, and all its actions start with `fluepdot.`, after the firmware.

[Deutsche Kurzfassung](#deutsch)

<p align="center">
  <img src="https://raw.githubusercontent.com/Subnet-Zero/klap-homeassistant/main/docs/preview.png" width="500" alt="Live picture of the display in Home Assistant"><br>
  <sub>What is on the display right now, as an image entity.</sub>
</p>

## What you can do with it

- Show text, icons, bars, and whole drawings, from a dashboard or an automation.
- Use the display for what it was built for: line number, destination, and stop.
- Rotate pages while nothing else is on, such as the date, the weather, or the next trash pickup.
- Let an alarm replace everything else, and keep the display quiet at night.
- Let water run across it.

## Requirements

- Home Assistant 2024.6 or newer. The Marketplace came with 2026.11, for older versions install by hand.
- A flip-dot display with the controller [fluepboard](https://fluepdot.readthedocs.io/) and the original [fluepdot firmware](https://github.com/Fluepke/fluepdot).
- A connection to it over HTTP. The firmware has no authentication, so keep the display in a network you trust.

<!-- ha-marketplace:exclude-start -->
## Installation

### With the Marketplace

[![Open this integration in the Marketplace of your Home Assistant.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Subnet-Zero&repository=klap-homeassistant&category=integration)

Or without the button:

1. Go to **Settings > Marketplace** and select **Add from link**.
2. Enter `https://github.com/Subnet-Zero/klap-homeassistant` and select **Add**. The Marketplace asks you to connect GitHub first if you haven't done that yet.
3. Open **Flipdot (fluepdot)** in the list and install it.

### By hand

Copy `custom_components/fluepdot` into the folder `custom_components` of your Home Assistant configuration, and restart Home Assistant.

<!-- ha-marketplace:exclude-end -->
## Setup

Go to **Settings > Devices & services > Add integration**, and select **Flipdot (fluepdot)**. Enter the address of the display, for example `192.168.1.50`. Home Assistant reads its size on its own.

| Option | Default | |
|---|---|---|
| Polling interval | 30 seconds | How often Home Assistant reads what is on the display, for the preview and to notice when something else writes to it |
| Rotation interval | 60 seconds | Time per page, unless the page has its own |

## Entities

Everything belongs to one device.

| Entity | |
|---|---|
| Image **Preview** | What is on the display right now |
| Text **Message** | Whatever you enter is shown |
| Notify **Notification** | The display as a target for `notify.send_message` |
| Select **Mode** | `rotation`, `date`, `manual`, or `off` |
| Selects **Font**, **Alignment** | Defaults for text |
| Select **Fluid simulation**, button **Play fluid simulation** | Selecting one plays it, the button plays it again |
| Switch **Display** | Off means blank, and nothing is written anymore |
| Switch **Quiet hours**, times **Quiet hours start** and **Quiet hours end** | On by default, from 22:00 to 6:30 |
| Switch **Differential rendering** | Only flips the dots that change |
| Numbers **Rotation interval**, **Set delay** | Time per page, and drive timing per column |
| Sensor **Content** | What is on, with source, priority, end, and counters as attributes |
| Sensors **Page**, **Pixels on** | |
| Binary sensors **Online**, **Quiet hours** | |
| Binary sensor **Foreign content** | On if something else has written to the display |
| Buttons **Clear**, **Date**, **Test pattern**, **Invert**, **Exercise pixels** | The last one is against stuck dots |

## Actions

| Action | |
|---|---|
| `fluepdot.send_text` | Show text, optionally with `icon`, `font`, and `align` |
| `fluepdot.send_lines` | Show up to three lines |
| `fluepdot.marquee` | Scroll text. You can hear that |
| `fluepdot.destination_sign` | Line number, destination, and stop, see below |
| `fluepdot.draw` | Write a whole picture: 16 lines, `X` for a dot, a space for none |
| `fluepdot.draw_bar` | Show a progress bar, optionally with a label |
| `fluepdot.set_pixel`, `fluepdot.clear_pixel` | Flip a single dot |
| `fluepdot.clear` | Turn all dots off |
| `fluepdot.effect` | Play a short animation: `wipe`, `dissolve`, `matrix`, `blink`, `snow`, or `invert` |
| `fluepdot.fluid` | Let water run across the display, see below |
| `fluepdot.show_page`, `fluepdot.reload_pages` | Show a page right away, or read the file with the pages again |
| `fluepdot.extract_fonts` | Measure the fonts of the firmware, so Home Assistant can set text in them. Clatters for several minutes |
| `fluepdot.set_rendering_timings` | Set the drive timings. Values that are too short leave dots stuck |

Most of them take a `duration` in seconds and a `priority`. With more than one display, an action goes to all of them, unless you set `device_id`.

Text is drawn in one of two ways, which you can choose with `mode`. With `device`, the display renders its own fonts. With `compose`, Home Assistant builds the whole picture, which is what makes centering, icons, several lines, and word wrap possible. Anything that is not aligned to the left uses `compose` on its own.

### Destination signs

```yaml
action: fluepdot.destination_sign
data:
  line_number: M29
  destination: Hauptbahnhof
  via: Rathaus
  duration: 60
```

The number sits in a box on the left, which is an `outline`, `filled`, or `none`. The stop is set in capitals of 3 × 5 dots, because a display with 16 rows has no room for more. If the destination is too wide, it gets a smaller font and is then cut off. With `scroll: true`, it runs through instead, while the box stays.

### Water

<p align="center">
  <img src="https://raw.githubusercontent.com/Subnet-Zero/klap-homeassistant/main/docs/fluid.gif" width="575" alt="A dam breaks on a display with 115 by 16 dots">
</p>

| Simulation | What happens |
|---|---|
| `pour` | Someone tips in a jug, the level rises, then the floor opens |
| `wave` | Waves roll in, break, and slam into the walls |
| `rain` | A few drops, a shower, then it eases off |
| `dam_break` | A dam goes, and the water shoots across and bounces back |
| `slosh` | A glass is tipped back and forth until it sloshes over |
| `drain` | A full tub, and someone pulls the plug |
| `fountain` | A pulsing fountain in a basin |
| `ripple` | A pond from above, with drops falling in |
| `surprise` | One of them at random |

```yaml
action: fluepdot.fluid
data:
  simulation: dam_break
  duration: 30   # the whole story always plays, shorter is faster
  text: HALLO    # optional, stays readable and is left standing
```

Each one ends with an empty display, or with just the text. It looks smoother with the switch **Differential rendering** on, because then only the dots that change are flipped.

## Pages

On its first start, the integration writes the file `fluepdot_pages.yaml` into your configuration folder. One page is on, the date. The others are examples to switch on: clock, trash pickup, weather, solar power with a bar, next bus, and laundry. Each page is a few templates:

```yaml
pages:
  - id: weather
    name: Weather
    enabled: true
    duration: 30
    mode: compose
    align: center
    lines:
      - "{{ state_attr('weather.home', 'temperature') | round(0) }}°"
      - "{{ states('weather.home') }}"

  - id: bus
    name: Next bus
    enabled: false
    sign:
      line_number: "{{ states('sensor.bus_line') }}"
      destination: "{{ states('sensor.bus_destination') }}"
      via: "{{ states('sensor.bus_via') }}"
```

A page can also have an `icon`, a `bar`, and a `condition` for when to show it. After a change, call `fluepdot.reload_pages`.

## Priorities and quiet hours

There are four priorities: `background` for the pages, `normal`, `high`, and `alarm`. A message only gives way to one with the same or a higher priority. When its time is over, the pages come back.

During quiet hours nothing is written, not even an alarm, and nothing is made up for afterwards. You can hear a flip-dot display, and half past six in the morning is not the time to replay the night.

## Known limitations

- The firmware answers `POST /pixel` with success, but does not flip the dot. That is why `fluepdot.set_pixel` and `fluepdot.clear_pixel` write the whole picture.
- The firmware lets everyone in the network write to the display. The binary sensor **Foreign content** notices that, but cannot prevent it.
- A frame takes about 0.2 seconds. Flip dots are mechanical and do not get much faster.

For a bug report, download the diagnostics from the menu of the integration, and mention the version of the firmware.

## Removal

Delete the entry under **Settings > Devices & services > Flipdot (fluepdot)**. Then remove **Flipdot (fluepdot)** in the Marketplace, or delete the folder `custom_components/fluepdot`, and restart Home Assistant. The file `fluepdot_pages.yaml` stays in your configuration folder.

## How this came to be

I had this integration written almost entirely by an AI, Claude Code, for my own display at home. I described what I wanted, reviewed the result, and tested it on the real hardware, where it runs every day. If it does not work with yours, please [open an issue](https://github.com/Subnet-Zero/klap-homeassistant/issues). There is no support contract behind this, and pull requests are welcome.

Until December 2026, this repository was called `Subnet-Zero/fluepdot-ha`. If you installed it from there, you don't have to do anything.

## Development

Two scripts draw in the terminal what the display would show, without Home Assistant:

```shell
python3 scripts/preview_sign.py --line 6 --destination "Bahnhof Altona"
python3 scripts/preview_fluid.py --sim dam_break
```

## Deutsch

Diese Integration macht aus einer Flipdot-Tafel mit der Firmware [fluepdot](https://github.com/Fluepke/fluepdot) ein Gerät in Home Assistant, mit deutscher Oberfläche. Sie zeigt Text, Laufschrift, Zielanzeigen wie im Bus, Symbole, Balken und Wasser. Dazu kommen ein Live-Bild der Tafel, Vorrang für wichtige Meldungen und eine Ruhezeit, in der nichts klappert.

**Einrichten:** Unter **Einstellungen > Marketplace** auf **Über Link hinzufügen** tippen, `https://github.com/Subnet-Zero/klap-homeassistant` eintragen und **Flipdot (fluepdot)** installieren. Vor Home Assistant 2026.11 den Ordner `custom_components/fluepdot` von Hand nach `custom_components` kopieren und Home Assistant neu starten. Dann unter **Einstellungen > Geräte & Dienste** die Integration **Flipdot (fluepdot)** hinzufügen und die Adresse der Tafel eingeben. Sie kennt keine Anmeldung, gehört also in ein Netz, dem du vertraust.

**Seiten:** Was die Tafel zeigt, wenn sonst nichts ansteht, steht in `fluepdot_pages.yaml`. An ist nur das Datum, Beispiele für Wetter, Abfuhr oder den nächsten Bus liegen bereit.

**Namen:** *Klap* ist Dänisch und heißt Klappe. So heißt auch [die App](https://github.com/Subnet-Zero/klap), mit der man vom Handy aus auf die Tafel schreibt. Sie geht den Weg über diese Integration, die Integration braucht sie aber nicht. Die Aktionen heißen nach der Firmware `fluepdot.`

## License

AGPL-3.0-or-later, see [LICENSE](LICENSE). Versions up to 1.2.2 were released under the MIT license.
