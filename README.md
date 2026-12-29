# <img src="public/icons/icon48.png" width="40" align="left"> Curtin Calendar

Export your Curtin timetable to an ICS file in one click.

[**Install from the Chrome Web Store**](https://chromewebstore.google.com/detail/gkofldgdkkcidpjikkoemccchhjhdlip) · [Privacy policy](https://curtincalextension.github.io/curtin-calendar/privacy-policy.html) · [Report an issue](https://github.com/curtincalextension/curtin-calendar/issues)

> This is an independent, unofficial project. It is not affiliated with, endorsed by, or sponsored by Curtin University.

## Features

- Full semester timetable exported to `.ics` for Google Calendar, Apple Calendar, Outlook and others
- Building, room and floor in every event, with Google Maps and Curtin campus map (MazeMap) links
- Perth, Perth City, Dubai and Midland campuses, Saturday classes, and online classes
- Progress bar, cancel button, plain-English errors, dark mode

## Usage

1. Log in to the [Curtin student portal](https://curtin-web.t1cloud.com) and open **My Classes**.
2. Click the Curtin Calendar icon in your toolbar.
3. Pick your semester and click **Download**.
4. Import the `.ics` file into your calendar app.

## Privacy

Your timetable is read in your browser and never sent to any server. The only external request is to MazeMap, to look up room locations. See the [privacy policy](https://curtincalextension.github.io/curtin-calendar/privacy-policy.html).

## Development

Requires Node 22 and [Bun](https://bun.sh).

```bash
git clone https://github.com/curtincalextension/curtin-calendar.git
cd curtin-calendar
bun install
bun run build   # output in build/
```

Load it in Chrome via `chrome://extensions` → **Developer mode** → **Load unpacked** → select `build/`.

| Command | Purpose |
|---|---|
| `bun run watch` | Rebuild on change |
| `bun run test` | Run tests (Vitest) |
| `bun run format` | Format with Prettier |
| `bun run pack` | Zip `build/` for release |

Semester start dates live in `knownYearOverrides` in `src/utils/format/getDates.ts`; add a new year there.

Contributions are welcome: use [Conventional Commits](https://www.conventionalcommits.org/), and run `bun run format`, `bun run test` and `bun run build` before opening a PR.

## Credits

Originally created by [SetroZ](https://github.com/SetroZ). Maintained by [curtincalextension](https://github.com/curtincalextension).

## License

[GPL-3.0](LICENSE)
