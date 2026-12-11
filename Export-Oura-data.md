# Export your Oura data

_Last updated: 2026-12-11._

**In short:** the export lives in Oura's **Membership Hub** on the web:
**Export data → Request your data**. Oura emails you when the file is ready,
and you download it from the Membership Hub. Oura says it may take up to 10
days. It works with or without an active membership.

## Steps

1. Sign in to the Oura **Membership Hub** with your Oura account.
2. Select **Export data**.
3. Select **Request your data**.
4. Wait for Oura's email to the address on your account.
5. Go back to the Membership Hub and download the export.

([Oura: Export & Share Your Oura Data](https://support.ouraring.com/hc/en-us/articles/360025441594))

Oura's article describes this on the Membership Hub, not in the Oura app.

## What's in the file

- Oura's article does not name the file format.
- Durations are in total seconds, not hours and minutes. For example, 24,030
  seconds is about 6 hours 40 minutes.

## Your right to a copy (EU and UK)

Oura's privacy policy (dated 15 June 2026) lists your right to access the
personal data Oura holds. To use your data rights, it says to email
`dataprotection@ouraring.com`
([Oura Health Privacy Policy](https://ouraring.com/privacy-policy)).

## Bring it into OpenValens

- **Oura account connection.** If your OpenValens server's operator has
  turned on the Oura connection, open **Settings → Integrations → Devices**
  in the web app and select **Connect**. It brings in overnight HRV, resting
  heart rate, sleep and daily steps, and stores Oura's Readiness score (not
  shown in the app yet). The first sync reads the last 30 days. See
  [Wearables](https://github.com/nip10/openvalens/wiki/Wearables).
- **Through your phone.** If the Oura app shares data with
  [Apple Health](https://github.com/nip10/openvalens/wiki/Export-Apple-Health-data) or [Health Connect](https://github.com/nip10/openvalens/wiki/Export-Health-Connect-data), the
  OpenValens app can read steps, heart rate, sleep and workouts from there.
- **The export file.** OpenValens can't import this file yet.

## Sources

Checked on 11 December 2026.

- [Oura: Export & Share Your Oura Data](https://support.ouraring.com/hc/en-us/articles/360025441594)
- [Oura Health Privacy Policy](https://ouraring.com/privacy-policy)

---

_This page is generated from [`docs/help/export/oura.md`](https://github.com/nip10/openvalens/blob/main/docs/help/export/oura.md). Edits made on the wiki are overwritten: change the source file through a pull request._
