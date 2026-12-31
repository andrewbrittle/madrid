# Trip planner (Madrid)

A copy of the Peru trip planner (same code, v261223.003) in its own folder, so the Madrid trip keeps its own data and its own app icon. Publish it to its own GitHub Pages folder, e.g. `trip/madrid/`.

**v261231.001 (31 Dec 2026):** this copy no longer takes the old-style Peru save (only an app in a `/peru/` folder may), and Settings has **Remove this trip**, which takes the trip off this app and goes back to the start screen.

An editable trip plan that runs entirely on the phone. After it's installed it needs no internet and no AI. Only two things ever go online: the weather forecast (it sends a town's position) and the search when adding a place (it sends the name typed). Both use Open-Meteo and need no account.

## Files

| File | What it is | Publish to GitHub? |
|---|---|---|
| `index.html` | The whole app: page, styles and code in one file | Yes |
| `sw.js` | Service worker: keeps a copy of the app files so it opens offline | Yes |
| `manifest.json` | Makes it installable ("Add to Home screen") | Yes |
| `icon-192.png`, `icon-512.png` | App icons | Yes |
| `peru-trip-data.json` | The starting plan for the Peru trip | **No.** It's personal, and `.gitignore` keeps it out |

The app on GitHub contains no trip data. The trip only exists in the data file and on the phone it's imported into.

## Getting it onto the phone

1. Publish the app files (not the data file) to a GitHub Pages folder, e.g. `trip/peru/`.
2. On the Pixel, open that address in Chrome and choose **Add to Home screen / Install app**.
3. Open the installed app and tap **Import a trip file**. Choose `peru-trip-data.json`, which you can send by WhatsApp, email or Drive. If the phone won't let you pick it, rename it to end in `.txt`.
4. Open Settings (⚙) and check that it says **Storage: protected**.

From then on the plan lives on the phone. Re-installing or changing the GitHub copy doesn't touch it.

## Using it

- **Day strip** along the top: tap a day. During the trip, the app opens on today.
- **📍 place button**: sets which town you're in, for one day or up to a later day. It's used for the weather. To add a town, type its name and tap **Find it** (needs internet), or **Add just the name**, which works offline but gets no weather. Towns can be removed there too.
- **＋ Add**: choose Activity, Travel, Stay or Note.
- **✎ Edit** on a card: change anything. **Day** moves it to another day, and there are also Duplicate and Delete.
- **↑ ↓**: reorder items within a day.
- **To do / ✓ Done / ✕ Skipped**: tap to cycle through an activity's status.
- **Appearance** (Settings): Auto follows the phone's light/dark mode, or choose Light or Dark.
- **Stays** are entered once, with check-in and check-out dates. The card shows on the check-in day, and the nights after get a "Staying at…" line, plus "Check out…" on the last day.
- **Overnight travel**: tick **Arrives the next day**, and the next day shows an "arrives 06:10" line.
- **Unfinished edits** are kept if you press Back or the phone closes the app. A bar offers **Carry on** or **Discard**.
- **Move the whole trip** (Settings): give a new first day, and every item, stay and place moves by the same number of days.
- **Outside the trip dates**: any item left outside is listed at the top, so it can be given a new day.
- **Weather**: the forecast reaches about 16 days ahead. When the app is online it fetches every town in that range, so the forecast is still there offline.

## Backups

The trip is stored in the browser's storage on the phone. Settings → **Save a backup file** saves the whole trip as a file, either through the share sheet (to Drive, email, etc.) as `.txt`, because Chrome on Android won't share `.json`, or to Downloads as `.json`. Import accepts either. A dot on ⚙ means there are changes since the last backup. **Import a trip file** loads a backup back in, replacing what's on the phone.

If the stored trip can't be read, the app says so and keeps it. **Save a copy** saves the damaged text so it can be repaired.

## Printing

Settings → Print offers three black-and-white layouts. On the phone's print screen, choose **Save as PDF** or a printer.

- **List, with all the details** (A4 portrait): every day in turn, with times, booking refs and notes.
- **Calendar with the plan** (A4 landscape): a Monday–Sunday grid. Each box has the date, day number, place, the hotel in bold on check-in days, and one short line per item: travel as "Bus 07:00 Cusco → Puno", activities by their "What", notes by their heading. It doesn't include notes, refs, opening hours or skipped activities. Long lines are cut after two lines, and a full box ends with "+2 more".
- **Calendar for scribbling** (A4 landscape): the same grid with only the date, place and hotel, leaving the boxes free to write in.

Up to four weeks fit on a calendar page; a longer trip carries on to a second page. Days before and after the trip show just a grey date.

## How the code is organised

`index.html` is split into numbered sections, each with a comment heading:

1. **Storage**: the trip is one JSON document. Its key starts with the folder the app is in (`tripPlanner/trip/peru/trip`), so a second trip published in another folder keeps its own data. Trips saved by versions before v261223.002 are moved across the first time the app opens. If the app is open twice, each copy picks up the other's changes.
2. **Dates**: every date is a `"YYYY-MM-DD"` string, so time zones can never shift a day.
3. **Items**: the four types, the fields each one has (`FIELDS`), ordering and moving.
4. **Rendering**: draws the day strip and the chosen day from the data.
5. **Editor**: the pop-up form. It edits a copy, and only **Save** changes the trip. The unfinished copy is kept as a draft.
6. **Settings**: trip dates (366 days at most), moving the trip, backup, import checks, print view.
7. **Weather**: Open-Meteo forecast for every town in range, cached so the last one shows offline.
8. **Start-up**: loads the trip, or shows the welcome screen.

## The trip data format

```json
{
  "schema": 1,
  "trip":   { "name": "Peru", "start": "2027-01-21", "end": "2027-02-06" },
  "cities": { "lima": { "name": "Lima", "lat": -12.05, "lon": -77.04 } },
  "days":   { "2027-01-22": { "city": "lima" } },
  "items":  [ { "id": "…", "type": "activity", "date": "2027-01-22", "order": 1, … } ]
}
```

Every item has a random `id` that never changes. It's tied to a `date` and has an `order` within that day, so moving an item only changes those two fields. Notes and status travel with it.

Fields by type:
- **activity**: `when`, `title`, `place`, `hours`, `notes`, `status` (`default` / `done` / `skipped`)
- **travel**: `mode` (`flight` / `bus` / `train` / `taxi` / `boat` / `walk` / `other`), `fromPlace`, `fromTime`, `toPlace`, `toTime`, `nextDay`, `service`, `ref`, `notes`
- **stay**: `name`, `checkIn`, `checkOut`, `address`, `ref`, `notes`. Its `date` always equals `checkIn`.
- **note**: `title`, `notes`

`cities` is the list of towns. It can start in the data file, and towns can be added or removed on the phone. One added by name only has no `lat` and `lon`, so it gets no weather.

## Versions

`APP_VERSION` in `index.html` and `CACHE_VERSION` in `sw.js` must match, and both should be bumped together for any change. The version is shown in Settings. Changing the app never touches the trip data. A phone picks up a new version in the background: open the app once while online, close it, and open it again.
