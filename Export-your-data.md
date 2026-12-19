# Export your health and fitness data

_Last updated: 2026-12-19._

Every app on this list lets you take a copy of your data. Where the export
lives, what file you get and how long it takes differ a lot. Each guide below
gives the current steps, checked against the company's own help pages in
December 2026 (each guide gives its date), and says honestly what OpenValens
can and can't bring in.

## Pick your app

| App                                 | Where the export lives                     | What you get              | How long                      |
| ----------------------------------- | ------------------------------------------ | ------------------------- | ----------------------------- |
| [Garmin](https://github.com/nip10/openvalens/wiki/Export-Garmin-data)                 | Garmin Account Data Management (web)       | ZIP with FIT files        | About 48 hours, up to 30 days |
| [Apple Health](https://github.com/nip10/openvalens/wiki/Export-Apple-Health-data)     | Health app on iPhone                       | ZIP with an XML file      | Runs on the phone             |
| [Health Connect](https://github.com/nip10/openvalens/wiki/Export-Health-Connect-data) | Android Settings → Health Connect          | ZIP to your cloud storage | Daily, weekly or monthly      |
| [Oura](https://github.com/nip10/openvalens/wiki/Export-Oura-data)                     | Oura Membership Hub (web)                  | A download in the Hub     | Up to 10 days                 |
| [WHOOP](https://github.com/nip10/openvalens/wiki/Export-WHOOP-data)                   | WHOOP app → Data Export                    | CSV files by email        | Minutes, up to 24 hours       |
| [Samsung Health](https://github.com/nip10/openvalens/wiki/Export-Samsung-Health-data) | Samsung Health app → Settings              | Files in My Files         | Not stated                    |
| [Zepp (Amazfit)](https://github.com/nip10/openvalens/wiki/Export-Zepp-Amazfit-data)           | Zepp app → Exercising user rights          | GPX, FIT or CSV files     | Not stated                    |
| [Huawei Health](https://github.com/nip10/openvalens/wiki/Export-Huawei-Health-data)   | HUAWEI ID → Privacy centre                 | A machine-readable copy   | After an identity check       |
| [Fitbit (Google)](https://github.com/nip10/openvalens/wiki/Export-Fitbit-data)        | Google Takeout, with Google Health         | ZIP archive               | Minutes to a few days         |
| [Withings](https://github.com/nip10/openvalens/wiki/Export-Withings-data)             | Health Dashboard → Download my data (web)  | CSV files                 | Not stated                    |
| [Polar](https://github.com/nip10/openvalens/wiki/Export-Polar-data)                   | account.polar.com → Download your data     | A download by email       | Not stated; 2 weeks to save   |
| [COROS](https://github.com/nip10/openvalens/wiki/Export-COROS-data)                   | Training Hub → Activity List (web)         | FIT or TCX by email       | Not stated                    |
| [Suunto](https://github.com/nip10/openvalens/wiki/Export-Suunto-data)                 | Suunto app, one workout at a time          | FIT or GPX                | Straight away                 |
| [Xiaomi Mi Fitness](https://github.com/nip10/openvalens/wiki/Export-Xiaomi-Mi-Fitness-data)  | Xiaomi account → Manage your data (web)    | Not stated                | Not stated                    |
| [MyFitnessPal](https://github.com/nip10/openvalens/wiki/Export-MyFitnessPal-data)     | Reports → Export (Premium)                 | ZIP of three CSV files    | By email                      |
| [Cronometer](https://github.com/nip10/openvalens/wiki/Export-Cronometer-data)         | Account → Account Data → Export Data (web) | CSV                       | Not stated                    |

## What OpenValens can bring in today

OpenValens does not import export files yet. That covers Apple's XML, the
Health Connect ZIP, Garmin FIT files and every vendor CSV. Your data still has
three ways in:

- **From your phone.** The OpenValens app for iPhone and Android reads
  [Apple Health](https://github.com/nip10/openvalens/wiki/Export-Apple-Health-data) and [Health Connect](https://github.com/nip10/openvalens/wiki/Export-Health-Connect-data):
  steps, heart rate, active calories, distance, weight, body fat, sleep and
  workouts. Many watch and ring apps write to those stores, so their data
  arrives this way. Turn it on in the app under **Settings → Health data**.
- **Straight from the device.** Many Garmin and Amazfit watches, Huawei and
  Xiaomi bands, rings, scales and heart-rate straps sync to the OpenValens
  app over Bluetooth, without the maker's cloud. See the
  [supported devices list](https://openvalens.com/devices).
- **From the vendor's cloud.** A server can connect Oura, WHOOP, Polar,
  Withings and Google Health accounts when its operator has turned that
  connection on. Look under **Settings → Integrations → Devices** in the web
  app. See [Wearables](https://github.com/nip10/openvalens/wiki/Wearables) for what each one brings in.

Keep the export file anyway. It is your own copy, and it holds more than any
sync does.

## Templates

- [Blood test tracker](https://github.com/nip10/openvalens/wiki/Blood-test-tracker-template): a spreadsheet for
  your lab results, with the reference range your lab printed.
- [Doctor visit summary](https://github.com/nip10/openvalens/wiki/Doctor-visit-summary-template): a printable
  page to fill in before an appointment.
- [Food diary](https://github.com/nip10/openvalens/wiki/Food-diary-template) and
  [food and symptom diary](https://github.com/nip10/openvalens/wiki/Food-and-symptom-diary-template): a sheet to
  print, one day per page, or a spreadsheet.
- [Blood pressure log](https://github.com/nip10/openvalens/wiki/Blood-pressure-log-template): a week of morning
  and evening readings, with how to measure at home.
- [Body measurement tracker](https://github.com/nip10/openvalens/wiki/Body-measurement-tracker-template):
  weight, waist, hips and more, with how to measure.
- [Preventive care checklist](https://github.com/nip10/openvalens/wiki/Preventive-care-checklist-template): a
  sheet for your own screening and check-up dates, to fill in from your
  country's list.
- Preventive care checklists for the [United States](https://github.com/nip10/openvalens/wiki/Preventive-care-checklist-US),
  [England](https://github.com/nip10/openvalens/wiki/Preventive-care-checklist-England) and
  [Portugal](https://github.com/nip10/openvalens/wiki/Preventive-care-checklist-Portugal).

## Taking your data out of OpenValens

OpenValens has its own exports, all on the **Clinical export** page. It gives
you a printable page or spreadsheets for an appointment, one JSON file for
another health app, and **Download everything**: one ZIP with all your records
and stored attachments. See [Data exports](https://github.com/nip10/openvalens/wiki/Data-exports).

---

_This page is generated from [`docs/help/export/README.md`](https://github.com/nip10/openvalens/blob/main/docs/help/export/README.md). Edits made on the wiki are overwritten: change the source file through a pull request._
